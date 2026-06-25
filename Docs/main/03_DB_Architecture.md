# NewsGraph DB 아키텍처

- 작성일: 2026-06-12
- 버전: v1.4
- 범위: **크롤링 → 수집 → 중복제거·선별 → AI API 취합 → 단일 가공 기사 제공** 파이프라인을 지탱하는 최소 핵심 스키마
- 위치: 본 문서가 데이터 모델의 기준(canonical). `02_PRD.md §8`은 요약 + 본 문서 참조.
- 용어 정의는 `02_PRD.md` 상단 "용어 정의" 섹션을 따른다.
- DBMS: PostgreSQL 16+ (중복제거는 휴리스틱 — URL 정규화 + 제목 Jaccard. 임베딩 의미 군집/`pgvector`, 지식 그래프/엔티티는 현재 범위 밖 → 6장 참고)

> v1.4 변경 요약: §2.3 중복제거 정책에 동시 수집 시 멱등 upsert(`ON CONFLICT`) 규칙 추가(04 §5.1 참조).
> v1.3 변경 요약: `keywords.domain` 규칙 명확화 — 미분류는 **NULL 저장**, 'general'은 프론트 표시 전용(저장값 아님). 04/06과 정합(정합성 패치 7번).
> v1.2 변경 요약: `keywords.domain` Core 승격(C-6, §2.2), `articles.category` 규칙 분류 명시(B-1, §2.3), `article_keywords.term` 정규화 규칙(B-4, §2.5), `keyword_daily_rank` 집계 SQL을 seed 조인 기준으로 교체(B-3, §2.8), `base_locale`=`keywords.language` 명시(B-5, §2.6), `articles.content` 비움 시점=모든 seed 리포트 생성 완료 후(C-5, §7).

## 1. 설계 원칙 (효율성 우선)

1. **꼭 필요한 컬럼만 만든다.** 용도가 불분명하거나 우선순위가 약한 컬럼, "나중에 쓸지도" 수준의 확장 컬럼은 생성하지 않는다.
2. 당장 불필요하지만 확장 가능성이 있는 항목은 **각 테이블 표 아래 "지금 만들지 않음(필요 시 추가)"** 목록으로만 남긴다.
3. 파생 가능한 값은 컬럼으로 저장하지 않고 **계산/뷰**로 처리한다. (예: 일별 키워드 랭킹 = 뷰)
4. 모든 표면 ID는 `BIGINT` 또는 `UUID` PK 1개로 단순화. 감사 컬럼(created_at 등)은 운영상 꼭 필요한 테이블에만.

> 표기: PK=기본키, FK=외래키, UQ=유니크. 타입은 PostgreSQL 기준.

## 2. 핵심 테이블 (7개 + i18n 변형 + 1 일별 집계)

### 2.1 `news_sources` — 크롤링 대상 뉴스 채널 마스터
크롤링해야 할 채널과 "어떻게/얼마나 자주" 수집할지를 정의. (예: CNN / RSS URL / US / en)

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| id | BIGINT PK | |
| name | VARCHAR | 채널명 (예: CNN, 연합뉴스, Reuters) |
| url | TEXT | 수집 진입점 (RSS feed URL / API 엔드포인트 / 사이트 URL) |
| channel_type | VARCHAR | `rss` \| `api` \| `web` — 수집 방식 분기에 필수 |
| country | VARCHAR | `US` \| `KR` \| `GLOBAL` 등 — 다국가 수집에 필수 |
| language | VARCHAR | `en` \| `ko` 등 — NLP 모델 라우팅에 필수 |
| is_active | BOOLEAN | 크롤링 on/off 제어 |
| crawl_interval_min | INT | 수집 주기(분) — 스케줄링(C-4) |
| last_crawled_at | TIMESTAMPTZ | 증분 수집 기준점 |
| tier | SMALLINT | 매체 등급(1=굵직/고신뢰 대표 매체, 2=일반). 출처 표시 시 대표 매체 선별 기준(기본 2) |

- **지금 만들지 않음(필요 시 추가):** `base_url`, `priority_weight`(세분화된 수집 가중 — 현재는 `tier`로 충분), `reliability_score`(정량 품질점수), `total_articles_count`(통계), `created_at/updated_at`(감사).
- **`tier` 추가 사유:** 크롤링 기사가 많아 출처를 전부 나열하면 목록이 과도해진다. 출처는 **대표·고신뢰 매체(tier 1) 위주로 표시 + "외 N개 매체"** 로 축약하기 위한 최소 신호. 정량 점수(`reliability_score`)는 과하므로 2단계 등급으로 단순화.
- **설계 판단 — 소스 단위 `category`는 두지 않음:** CNN·Reuters 등 주요 채널은 전 영역(경제/정치/...)을 보도하므로 소스 단위 영역 분류는 변별력이 낮다. **영역은 기사 단위(`articles.category`)로 부여**하는 것이 정확하고 효율적이다.

### 2.2 `keywords` — 수집 특정어(seed) 마스터
"무엇을 수집할지" 정의하는 키워드 영역 테이블. (예: 전쟁, 경제, 삼성전자, Tesla). **이 테이블의 모든 행이 곧 seed** 이므로 별도 seed 플래그가 필요 없다.

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| id | BIGINT PK | |
| term | VARCHAR UQ | 수집 키워드 (원어 기준, 수집 단계 번역 없음 — C-1) |
| language | VARCHAR | 매칭 언어 (en/ko 등) — 키워드-기사 언어 동일 매칭(C-1) 및 `base_locale` 결정 기준 |
| domain | VARCHAR NULL | 키워드 카테고리 그룹. 저장 허용값: economy / politics / tech / world (확장 가능). UI 카테고리 필터 및 리포트 섹셔닝에 사용. **미분류는 NULL로 저장**하고 프론트에서 'general'로 **표시만** 한다('general'은 DB 저장값이 아님 — 06 §3) |
| is_active | BOOLEAN | 수집 on/off |

- **지금 만들지 않음(필요 시 추가):** `synonyms TEXT[]`(표기변형/동의어 매칭 필요해질 때), `created_by/created_at`.

### 2.3 `articles` — 수집 원문 기사
크롤링된 개별 기사. 가공(단일 쟁점 요약)의 입력원.

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| id | BIGINT PK | |
| source_id | BIGINT FK→news_sources | 출처 채널 |
| url | TEXT UQ | 원본 링크 (출처 표시용) |
| url_normalized | TEXT | 정규화 URL(추적 파라미터·모바일/http(s)·끝 슬래시 제거) — 정확 중복 식별(FR-005) |
| title | TEXT | 제목 (제목 Jaccard 근접중복 판정 입력) |
| content | TEXT | 원문 본문 (가공 입력용). 보존정책은 §7 — 가공 후 축약/파기 대상 |
| language | VARCHAR | 본문 언어 |
| category | VARCHAR | 기사 단위 영역(economy/politics/tech/world/general). 수집 시 RSS 카테고리 태그 또는 URL 경로 패턴으로 규칙 기반 부여(`04_Backend_Guide.md §4` 단계 2.5). NLP 자동 분류는 후속 옵션 |
| published_at | TIMESTAMPTZ | 원문 발행 시각 |
| crawled_at | TIMESTAMPTZ | 수집 시각 (일 단위 집계 기준) |

- **지금 만들지 않음(필요 시 추가):** `embedding vector`(**임베딩 의미 군집 도입 시 추가** — 휴리스틱 중복제거가 못 잡는 의미적 중복/군집 품질이 필요하거나 일 기사량이 매우 클 때. 도입 시 pgvector, 예 BGE-M3 1024d), `content_hash`(본문 해시 기반 중복 보강이 필요할 때), `summary`(기사별 자체요약 — 단일 가공물은 `generated_articles`로 분리), `priority_score`, `sentiment_label/score`(감성분석 도입 시), `partition_date`(데이터량 증가 시 날짜 파티셔닝), `metadata JSONB`.
- **중복제거 정책(Core, 임베딩 불요):** ① `url_normalized` UQ로 정확 중복 차단 → ② 동일 키워드·근접 발행시각 기사 간 **제목 Jaccard 유사도**(임계값 예 0.45)로 근접중복 묶기. 의미적 중복(완전 재작성된 제목)까지 필요해지면 그때 `embedding` 도입.
- **동시 수집 시 쓰기 정합:** 여러 워커가 동일 기사를 동시 INSERT할 수 있으므로 적재는 `INSERT ... ON CONFLICT (url) DO NOTHING/UPDATE` 멱등 upsert로 한다(check-then-insert 금지). 상세는 `04_Backend_Guide.md §5.1`.

### 2.4 `article_seeds` — 기사 ↔ 매칭된 특정어 (M:N)
어떤 특정어로 그 기사가 수집됐는지 기록. 특정어×일자 그룹핑(C-3)과 일별 수집량 집계(C-2)에 필수.

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| article_id | BIGINT FK→articles | |
| keyword_id | BIGINT FK→keywords | 매칭된 seed |

- PK: (article_id, keyword_id)
- **지금 만들지 않음:** `matched_field`(title/body 어디서 매칭됐는지), `match_count`.

### 2.5 `article_keywords` — 기사 ↔ 추출 키워드 + 점수 (C-2 랭킹)
NLP로 추출한 키워드(개방 어휘, seed에 없을 수 있음)와 랭킹 점수. seed는 점수 상한으로 항상 최상위 고정.

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| article_id | BIGINT FK→articles | |
| term | VARCHAR | 추출 키워드 (open vocabulary → 텍스트) |
| score | FLOAT | 랭킹 점수 (빈도+동시출현+의미가중 하이브리드) |

- PK: (article_id, term)
- **지금 만들지 않음:** `rank`(score 정렬로 대체), `freq`/`cooccurrence_score`(점수 분해 저장이 필요할 때), `is_seed`(keywords 조인으로 판별).
- **term 정규화 규칙**: 저장 전 소문자 변환(lowercasing) + 앞뒤 공백 제거(trim)를 적용한다. 어형 변화(lemmatization)는 KeyBERT/YAKE 추출 시 keyphrase 단위로 반환되므로 추가 정규화하지 않되, 동일 의미 합산이 필요해지면 `lemma` 컬럼을 후속 추가한다.

### 2.6 `generated_articles` — 단일 쟁점 가공 기사 (C-3)
특정어×일자별로 1건 생성되는 최종 산출물의 **로케일 독립 메타**. 텍스트(헤드라인/본문)는 로케일별로 `generated_article_i18n`에 분리 보관(다국어 ko/en — FR-012).

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| id | BIGINT PK | |
| seed_keyword_id | BIGINT FK→keywords | 어떤 특정어의 쟁점인지 |
| issue_date | DATE | 당일 기준 |
| base_locale | VARCHAR | 1차 생성 언어. `keywords.language`를 따른다(`04_Backend_Guide.md §9`). 번역 변형의 원본 |
| created_at | TIMESTAMPTZ | 생성 시각 |

- UQ: (seed_keyword_id, issue_date) — "특정어×일자 = 단일 쟁점" 보장
- **지금 만들지 않음(필요 시 추가):** `quality_score`(품질평가 자동화 시), `published BOOLEAN`(게시 워크플로우 도입 시), `related_tickers`(주식 모듈 도입 시), `model_used`(생성 모델 추적 시).

### 2.6b `generated_article_i18n` — 가공 기사 로케일별 텍스트 (FR-012)
하나의 쟁점(`generated_articles`)에 대해 로케일별 표시 텍스트를 보관. 1차 생성 후 LLM 번역으로 반대 언어 변형 적재.

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| generated_article_id | BIGINT FK→generated_articles | |
| locale | VARCHAR | `ko` \| `en` |
| headline | TEXT | 헤드라인 |
| summary | TEXT | 핵심 요약(3문장) |
| body | TEXT | 본문 (①일어난 일 ②현재 상황 ③전망) |
| tags | TEXT[] | 관련 키워드 태그 |

- PK: (generated_article_id, locale). 출처(`generated_article_sources`)는 로케일 독립이므로 부모(`generated_articles`)에만 연결(매체명/링크는 번역하지 않음).
- 조회: 사용자 로케일 변형이 없으면 `base_locale`로 폴백.

### 2.7 `generated_article_sources` — 가공 기사 출처 스냅샷
가공 기사가 근거한 출처. **원문 기사는 보존주기(§7) 후 파기되므로, 출처 표시에 필요한 값을 생성 시점에 스냅샷(비정규화)으로 저장**한다. (부록 A 출처 노출 + 원문 파기 양립)

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| id | BIGINT PK | |
| generated_article_id | BIGINT FK→generated_articles | |
| source_name | VARCHAR | 매체명 (예: Reuters) |
| title | TEXT | 원문 제목 |
| url | TEXT | 원문 링크 |
| published_at | TIMESTAMPTZ | 원문 발행일 |
| is_primary | BOOLEAN | 대표·고신뢰(tier=1) 매체 여부 — 출처 목록 상위 노출 대상 |

- 표시 규칙: `is_primary` 우선 상위 N개 노출 + 전체 건수로 "외 N개 매체"(PRD FR-009).
- `article_id` FK는 두지 않음(원문 파기 후 무효가 되므로). 추적이 필요하면 nullable로 추가 가능.

### 2.8 `keyword_daily_rank` — 일별 키워드 랭킹 (영속 스냅샷)
C-2의 "일 단위 키워드 빅데이터" 자산. **원문/추출키워드는 보존주기 후 파기**되므로, 일별 랭킹은 **매일 1회 집계해 영속 테이블로 적재**한다(원문 파기와 무관하게 장기 보존).

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| id | BIGINT PK | |
| day | DATE | 집계 일자 |
| keyword_id | BIGINT FK→keywords | 어떤 seed 맥락의 랭킹인지 |
| term | VARCHAR | 키워드(추출어) |
| score | FLOAT | 당일 누적 점수 |
| article_count | INT | 해당 키워드 출현 기사 수 |

- UQ: (day, keyword_id, term). 적재 쿼리(개념):

```sql
-- 매일 1회: seed별로 해당 기사군의 추출 키워드를 집계
INSERT INTO keyword_daily_rank (day, keyword_id, term, score, article_count)
SELECT
  date(a.crawled_at)   AS day,
  aseed.keyword_id     AS keyword_id,
  ak.term              AS term,
  SUM(ak.score)        AS score,
  COUNT(DISTINCT a.id) AS article_count
FROM article_keywords ak
JOIN articles a ON a.id = ak.article_id
JOIN article_seeds aseed ON aseed.article_id = a.id
WHERE date(a.crawled_at) = CURRENT_DATE - 1  -- 전일 집계
GROUP BY day, aseed.keyword_id, ak.term;
```

- 이 테이블은 보존주기 파기 대상이 아니다(장기 보존). 원본 `article_keywords`만 파기된다.

## 3. 관계도 (ER 개요)

```
news_sources ──1:N──> articles ──1:N──> article_keywords        (추출 키워드+점수, C-2)
                          │
keywords ──N:M(article_seeds)── articles                        (수집 트리거 특정어, C-1)
   │
   └──1:N──> generated_articles ──1:N──> generated_article_sources (출처 스냅샷, 원문 파기와 독립)
                     │            (단일 쟁점 가공물, C-3)
                     └──1:N──> generated_article_i18n          (로케일별 텍스트 ko/en, FR-012)

article_keywords ──(일 1회 집계)──> keyword_daily_rank (영속, 파기 제외)
```

## 4. 파이프라인 ↔ 테이블 매핑

| 단계 | 동작 | 관련 테이블 |
| --- | --- | --- |
| 수집 대상 정의 | 채널/특정어 등록 | `news_sources`, `keywords` |
| 크롤링(C-1, C-4) | 동시 수집 → 원문 저장 | `articles` (+ `news_sources.last_crawled_at` 갱신) |
| 특정어 필터 | 매칭 기사 연결 | `article_seeds` |
| 키워드 추출·랭킹(C-2) | NLP 추출+점수 | `article_keywords` → 집계 적재 `keyword_daily_rank` |
| 중복제거·선별(FR-005) | URL 정규화 + 제목 Jaccard | `articles.url_normalized`, `articles.title` |
| 단일 쟁점 생성(C-3) | AI API 요약 1건 | `generated_articles` + `generated_article_sources` |
| 제공 | 웹앱 조회 | 위 전체 조회 |

## 5. 핵심 인덱스 (최소)

- `articles(url)` UQ, `articles(url_normalized)` UQ(정확 중복 차단), `articles(crawled_at)` (임베딩 도입 시 `articles USING ivfflat (embedding)` 추가)
- `news_sources(is_active, last_crawled_at)` — 스케줄러 조회
- `article_keywords(term)` — 키워드 집계
- `generated_articles(seed_keyword_id, issue_date)` UQ

## 6. 현재 범위 밖 (후속 단계에서 도입 검토)

아래는 지금 만들지 않는다. 해당 기능을 실제로 착수할 때 별도 설계로 추가한다.

- `entities`, `article_entities` — 지식 그래프/NER 관계 (그래프 기능 본격화 시. PostgreSQL + Apache AGE 또는 Neo4j)
- `sentiment_*`, `stock_*`(ticker_resolver/sentiment_index/correlation) — 주식 연관 분석 모듈
- `users`, `oauth_accounts` — 웹앱 인증/관리자 (FR-011 착수 시)
- **회원·구독·내 공간·PDF(FR-013) 신규 테이블** — `users`(role/locale/status), `subscriptions`, `entitlements`(또는 plan 플래그), `saved_reports`(내 공간: user_id+generated_article_id), `pdf_downloads`(다운로드 감사: user_id/issue_date/keyword_ids/watermark_id/file_hash/ip). 접근통제·결제·워터마크·감사 정책은 `08_Security_Guide.md`. (`keywords.domain`은 카테고리 내비를 위해 §2.2에서 Core로 승격됨)
- `crawl_runs`(수집 작업 로그) — 운영 모니터링 도입 시
- `articles.embedding`(pgvector) — **임베딩 의미 군집 도입 시 추가**(FR-005 후속 조건). Core는 휴리스틱 중복제거로 충분
- 별도 벡터 DB(Qdrant)/그래프 DB(Neo4j) 분리 — 트래픽·데이터 증가 시 `pgvector`/AGE에서 이전

## 7. 데이터 보존·자동 파기 (Retention)

원문 기사는 당일 취합 후 재사용 가치가 급격히 떨어지고, 시간이 지나면 정보성도 낮아진다. 또한 원문 전문을 오래 보관할수록 저작권 리스크가 커진다(부록 A). 따라서 **원본은 짧게, 가공·집계 자산은 길게** 보존한다.

| 데이터 | 보존 | 파기 방식 |
| --- | --- | --- |
| `articles.content`(원문 본문) | **가공 완료 후 NULL 처리** | `generate_daily_issue`가 해당 기사를 참조하는 **모든 활성 키워드의 당일 리포트 생성을 완료한 후** NULL 처리. 즉 "가공 완료" = 해당 기사가 속한 모든 seed×일자의 `generated_articles`가 생성 완료된 시점(`04_Backend_Guide.md §9 purge_content`) |
| `articles`(메타), `article_seeds`, `article_keywords` | **30일** (권장) | 일 1회 `crawled_at < now()-30d` 행 삭제(파티션이면 DROP) |
| `keyword_daily_rank` | **장기 보존**(파기 제외) | — (C-2 자산) |
| `generated_articles` + `generated_article_sources` | **장기 보존**(파기 제외) | — (제품 산출물·출처 스냅샷) |
| `news_sources`, `keywords` | 영구(마스터) | — |

- **권장 주기 = 30일** (사용자 제안 3개월보다 단축 추천). 근거: ① 당일 리포트·출처 스냅샷·일별 랭킹이 이미 영속 저장되어 원본 재사용 필요가 낮음, ② 30일이면 재생성·정정·수일~수주 추세 맥락에 충분한 버퍼, ③ 원문 보관 최소화로 저장 비용·저작권 리스크 동시 감소.
- 더 공격적으로는 **14일**까지 단축 가능(저장/리스크 더 절감, 재처리 버퍼는 축소). 보수적으로 가려면 30일 유지.
- 구현: 날짜 파티셔닝(`partition_date`) 도입 시 오래된 파티션 **TRUNCATE/DROP**가 DELETE보다 효율적. 보존주기는 `config_back.json`(예: `global.retention.article_days`)으로 설정화.



