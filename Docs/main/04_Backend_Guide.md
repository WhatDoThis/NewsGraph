# NewsGraph 백엔드 가이드

- 작성일: 2026-06-12 / 버전: v1.3
- 전제 문서: `02_PRD.md`(Core 범위), `03_DB_Architecture.md`(스키마), `01_Architecture.md`(코드 규칙)
- 용어 정의는 `02_PRD.md` 상단 "용어 정의" 섹션을 따른다.
- 원칙: 최소화·효율화·정확한 기능정의. Core 범위만 다루며 후속(§9) 기능은 제외.

> v1.3 변경 요약: §5.1 동시 쓰기·트랜잭션 정책 신설(멱등 upsert·fetch 트랜잭션 분리·커넥션 풀·데드락 재시도·격리수준, PostgreSQL 전제 + SQLite 프로토타입 단서).
> v1.2 변경 요약: §2 기술 스택 LLM 항목을 확정 모델(Claude Sonnet 4.6 / Gemini Flash 비용 모드 / Ollama)로 갱신(정합성 1번), `/admin/keywords` domain 허용값에서 'general' 제거·미분류는 NULL 명시(정합성 7번).
> v1.1 변경 요약: 패키지 트리 재정비(`dedup/` 도메인 승격·A-4, `shared/config/`·infrastructure/storage 역할·A-1/A-2, workers/api 오케스트레이션 주석·A-3), 파이프라인에 카테고리 분류(2.5)·언어 동일 매칭(C-1)·term 정규화(B-4)·dedup↔selector 책임표(C-3) 추가, API `references`→`sources` rename(D-3)·keywords.domain/tier 등록 필드(B-2/C-6), base_locale 결정·content 비움 조건(B-5/C-5) 명시.

## 1. 역할과 책임 (한 줄 정의)

특정 키워드로 다채널 뉴스를 **동시 수집** → 키워드 추출·랭킹 → 휴리스틱 중복제거·대표 선별 → **AI로 당일 단일 쟁점 기사 생성** → REST API로 제공한다.

## 2. 기술 스택 (Core)

| 구분 | 기술 |
| --- | --- |
| 언어/런타임 | Python 3.12 |
| API | FastAPI + Uvicorn |
| 수집 | feedparser(RSS), httpx(async), Trafilatura(본문), Playwright(JS 필요 시) |
| 동시성 | asyncio + httpx (I/O), 프로세스 풀 (CPU) |
| 스케줄/큐 | Celery + Redis + Celery Beat |
| NLP | KeyBERT 또는 YAKE (+ spaCy NER 선택) |
| 중복제거 | URL 정규화 + 제목 Jaccard (rapidfuzz) — 임베딩 불요 |
| LLM(요약) | **Claude Sonnet 4.6 (Anthropic API, Batch)** ↔ Gemini 2.5→3.5 Flash (비용 모드) ↔ Ollama (로컬) — 설정 전환. 근거 `07 §6.2` |
| DB | PostgreSQL 16+, SQLAlchemy 2.x (+ Alembic) |
| 설정 | `Env/config_back.json` 로더 |

> 후속 도입(현재 미사용): 임베딩 의미 군집(sentence-transformers BGE-M3)+pgvector, Qdrant, Neo4j/AGE, FinBERT/Flair/BERTopic, Prefect/Dagster, WebSocket. (PRD §5.2, §9)

## 3. 패키지 구성 (Backend/)

도메인 우선 패키징(아키텍처 룰 §2). 도메인 간 직접 import 금지 → `shared/` 경유.

```
Backend/
├── shared/            # 로깅, 예외, 공통 타입, DTO(도메인 간 전달용 Pydantic 스키마)
│   └── config/        #   Env/config_back.json 로딩·검증 (공통 설정 로더)
├── crawler/           # [도메인] 수집 (C-1, C-4)
│   ├── feeds/         #   RSS 수집 (feedparser)
│   ├── apis/          #   News API 클라이언트 (키워드 질의)
│   ├── scrapers/      #   본문 추출 (Trafilatura/Playwright)
│   ├── filters/       #   특정어 매칭 필터 + 카테고리 규칙 분류
│   └── source_manager/#   news_sources CRUD
├── nlp/               # [도메인] 키워드 추출·랭킹 (C-2)
│   ├── keywords/      #   추출·랭킹 (KeyBERT/YAKE)
│   └── ner/           #   (선택) 경량 NER 보강
│   # embedding/ 은 후속(임베딩 의미 군집 도입 시)
├── dedup/             # [도메인] 중복제거·URL 정규화 (FR-005) — 모델 아닌 문자열/URL 비교
│   ├── url_normalizer/   #   URL 정규화(정확 중복)
│   └── title_similarity/ #   제목 Jaccard 유사도(근접 중복)
├── generator/         # [도메인] 선별 + 단일 쟁점 생성 (C-3)
│   ├── selector/      #   중복제거 결과 중 tier·최신성·매칭수 기준 상위 K 선별
│   ├── summarizer/    #   LLM 요약 (3요소 구조) + ko/en 번역 변형
│   └── formatter/     #   Sources(출처 목록) 포맷
├── storage/           # infrastructure 세션/클라이언트를 주입받아 CRUD/캐시 수행 (Repository·캐시 래퍼)
│   ├── rdb/           #   SQLAlchemy 리포지토리
│   └── cache/         #   Redis 래퍼
├── api/               # FastAPI
│   ├── routes/        #   엔드포인트 (오케스트레이션: 여러 도메인 Service import 허용)
│   ├── middleware/    #   에러/로깅
│   └── auth/          #   관리자 JWT
├── workers/           # Celery 태스크 (crawl/analyze/generate) — 오케스트레이션: 여러 도메인 Service import 허용. 도메인 간 전달은 shared/ DTO 사용
└── infrastructure/    # 외부 연결 세션/클라이언트 인스턴스 생성·관리 (DB 세션 팩토리, Redis 풀, LLM API 클라이언트, Playwright 인스턴스)
```

- 파일명 규칙: `{기능}_{역할}.py` (router/service/repository/schema/types/utils/worker). 150줄 초과 시 기능 분리.
- 도메인 패키지 간 직접 import 금지. `workers/`·`api/routes/`만 오케스트레이션 레이어로서 여러 도메인 Service를 import할 수 있고, 도메인 간 데이터 전달은 `shared/` DTO로 한다(아키텍처 룰 §2).

## 4. 핵심 처리 플로우 (파이프라인)

| 단계 | 트리거 | 동작 | 담당 | 결과 |
| --- | --- | --- | --- | --- |
| 1. 수집 | Celery Beat (소스별 주기) | 소스 동시 fetch → 본문 추출 | `crawler` | `articles` 적재, `news_sources.last_crawled_at` 갱신 |
| 2. 필터 | 1 직후 | 활성 키워드와 매칭. **매칭 시 `keywords.language == articles.language` 조건을 AND로 적용** | `crawler/filters/` | `article_seeds` 연결 |
| 2.5 분류 | 수집 직후(필터와 함께) | 소스의 RSS 카테고리 태그 또는 URL 경로 패턴으로 규칙 기반 분류. 매칭 불가 시 'general' | `crawler/filters/` | `articles.category` 값 설정 |
| 3. 분석 | 적재 이벤트/배치 | 키워드 추출·랭킹(`nlp`) + 중복제거(`dedup`). **추출 term은 저장 전 lowercase + trim 정규화 적용(03 §2.5)** | `nlp`, `dedup` | `article_keywords`, `articles.url_normalized` |
| 4. 생성 | 일 1회 (키워드×일자) | 대표 선별(`generator/selector`)→LLM 요약(`summarizer`) | `generator` | `generated_articles`, `generated_article_i18n`, `generated_article_sources` |
| 5. 제공 | 사용자 요청 | 조회 | `api` | JSON 응답 |

**3단계(중복제거) vs 4단계(입력 선별) 책임 구분:**

| 단계 | 담당 | 책임 | 기준 |
| --- | --- | --- | --- |
| 3. 중복제거 | `dedup/` | 동일·근접 중복 기사를 **제거**(1건만 남김) | URL 정규화(정확 중복) + 제목 Jaccard ≥ 0.45(근접 중복) |
| 4. 입력 선별 | `generator/selector/` | 중복 제거된 기사 중 LLM 입력으로 **상위 K개를 선택** | tier(1 우선) → published_at(최신 우선) → 매칭 키워드 수(다 우선). K = 설정값(기본 15) |

> dedup = "같은 뉴스 걸러내기". selector = "좋은 뉴스 고르기". 둘은 순차 실행이며 책임이 다르다.

- 일별 키워드 랭킹은 `keyword_daily_rank`에 일 1회 집계 적재(원문 파기와 독립).
- 중복제거는 **휴리스틱**(URL 정규화 + 제목 Jaccard, 비용 0). 선별된 상위 K개를 LLM 입력으로 전달하고 LLM이 의미적 종합/쟁점 수렴을 수행. 임베딩 의미 군집은 후속(PRD FR-005 도입 조건).

## 5. 동시성 모델 (C-4)

- **수집 단위 = 소스/질의** (키워드 아님 — 키워드 증가가 크롤 부하를 늘리지 않음, PRD C-4).
- RSS/웹: 소스 목록을 `asyncio.gather` + 세마포어(동시 한도)로 병렬 fetch. 본문 추출 등 CPU 작업은 프로세스 풀.
- News API(키워드 질의형): 활성 키워드별 질의를 동시 실행.
- 분산 확장: Celery 워커 수평 확장. 소스별 `crawl_interval_min`으로 스케줄.
- 외부 호출은 robots.txt/ToS 준수 throttle + 재시도(지수 백오프) 적용.

### 5.1 동시 쓰기·트랜잭션 정책 (PostgreSQL 전제)

여러 워커가 한 테이블에 동시 INSERT하는 것 자체는 문제가 아니다. PostgreSQL은 MVCC·행 단위 락이라 서로 다른 행의 동시 INSERT는 막히지 않는다. 실제 위험 지점과 규칙은 다음과 같다.

- **멱등 쓰기(upsert) 필수**: `articles`(`url`/`url_normalized` UNIQUE)는 신디케이션으로 동일 기사를 두 워커가 거의 동시에 넣을 수 있다. **`SELECT 존재확인 후 INSERT`(check-then-insert) 금지** → `INSERT ... ON CONFLICT (url) DO NOTHING/UPDATE`로 처리. `article_seeds`/`article_keywords`(복합 PK)도 `ON CONFLICT (...) DO NOTHING`. 크롤러 재실행에도 안전(멱등).
- **fetch/parse는 트랜잭션 밖**: 외부 HTTP 수집·본문 추출을 DB 트랜잭션 안에서 수행하지 않는다(커넥션·락을 네트워크 I/O 동안 점유 → 동시성 급락). 수집·파싱 → (트랜잭션 밖) → **짧은 쓰기 트랜잭션으로 INSERT만**. 대량은 배치 INSERT(`executemany`)/`COPY`.
- **커넥션 풀 정합**: 워커 동시성 한도 ↔ SQLAlchemy 풀 크기를 맞추고 `max_connections`를 넘기지 않게 한다. 워커가 수십 개 이상이면 PgBouncer(트랜잭션 풀링) 도입.
- **세션 수명**: 워커/태스크당 세션 1개, 작업 종료 즉시 commit/close(컨텍스트 매니저 — §8).
- **데드락/직렬화 오류**: 트랜잭션을 짧게 + 락 순서 일관 유지. 드물게 발생하면 지수 백오프로 재시도(§5 재시도 정책 재사용).
- **격리수준**: 기본 `READ COMMITTED`로 충분(INSERT 위주 + 일 1회 배치 집계). `keyword_daily_rank`는 단일 writer 배치라 카운터 경합 없음.

> SQLite 프로토타입은 writer가 1개로 제한되므로 위 규칙 중 'upsert·짧은 트랜잭션'은 동일하게 유효하되, 동시 쓰기는 WAL 모드 + 단일 writer 일괄 적재로 우회한다(운영 전 PostgreSQL 전환 전제).

## 6. API 명세 (REST, 최소)

기본 prefix `/api/v1`. 응답은 JSON. 인증은 관리자 엔드포인트에만 적용(Bearer JWT). 콘텐츠 응답은 로케일 인지: `?locale=ko|en`(또는 `Accept-Language`)로 ko/en 텍스트 반환, 미지정/누락 시 `base_locale` 폴백(FR-012).

### 6.1 공개(Public) — 프론트 소비
| 메서드 | 경로 | 설명 | 주요 응답 필드 |
| --- | --- | --- | --- |
| GET | `/keywords` | 활성 키워드 목록(셀렉트박스용). `?domain=economy` 필터 지원 | `[{id, term, language, domain}]` |
| GET | `/issues?keyword_id=&date=` | 키워드의 (당일/지정일) 단일 쟁점 기사. date 생략 시 최신 | `{id, keyword, issue_date, headline, summary, body, tags, sources{items,shown,total}}` |
| GET | `/issues/{id}` | 단일 쟁점 기사 상세 | 위와 동일 |
| GET | `/keywords/{id}/issues` | 해당 키워드의 일자별 쟁점 아카이브 | `[{id, issue_date, headline}]` |
| GET | `/keywords/{id}/rank?date=` | seed별 일별 추출 키워드 랭킹(상위 N) | `[{term, score, rank}]` |

- `sources` 응답(구 `references`에서 rename — D-3): `{ items: [{ source_name, title, published_at, url }], shown: n, total: m }`. `items`는 **대표·고신뢰 매체(`tier=1`) 우선 + 최신순으로 상위 N개(기본 5~8)만** 포함하고, `total`로 전체 매체 수를 알려 프론트가 "외 (m-shown)개 매체"로 축약 표시. 동일 매체 중복은 1개로 합침. 문장별 인용 마커는 선택(기본 미사용).

### 6.2 관리자(Admin) — JWT 필요
| 메서드 | 경로 | 설명 |
| --- | --- | --- |
| POST | `/admin/login` | 관리자 로그인 → JWT 발급 |
| GET/POST | `/admin/keywords` | 키워드 목록/등록 (등록 즉시 수집 대상) |
| PUT/DELETE | `/admin/keywords/{id}` | 키워드 수정(is_active 등)/삭제 |
| GET/POST | `/admin/sources` | 소스 목록/등록 |
| PUT/DELETE | `/admin/sources/{id}` | 소스 수정/삭제 |
| POST | `/admin/issues/{keyword_id}/regenerate?date=` | 단일 쟁점 재생성(수동 트리거) |

- POST `/admin/keywords` 필드: term, language, is_active, **domain(economy/politics/tech/world 등, nullable — 미분류는 NULL로 저장, 프론트에서 'general'로 표시. 'general'은 저장값 아님)**.
- POST `/admin/sources` 필드: name, url, channel_type, country, language, crawl_interval_min, is_active, **tier(기본값 2, 관리자가 1로 지정 시 출처 대표 매체로 취급)**.
- 페이지네이션: 목록형은 `?page=&size=` (기본 size=20).
- 에러 응답 표준: `{ error: {code, message} }` + 적절한 HTTP 상태코드.

## 7. 설정 연동 (`Env/config_back.json`)

- `shared`의 설정 로더가 `db`/`global`/패키지 섹션을 읽어 주입(코드 하드코딩 금지).
- 키 매핑(예): `db.relational`(PostgreSQL), `global.server`(host/port), `global.security.jwt_secret`, 패키지 섹션 `crawler`(동시 한도/타임아웃), `generator`(LLM provider/model/키).
- 시크릿이 채워진 config는 커밋 금지(.gitignore 권장, PRD 부록 A·아키텍처 룰 §5.4).

## 8. 에러 처리·자원·로깅 (프로젝트 규칙 준수)

- 외부 호출(DB/HTTP/LLM/파일)은 try/except로 감싸고, 에러 로그에 함수명 + 핵심 변수값 포함.
- 가드절(early return)로 예외 선처리, 3중 이상 중첩 회피.
- DB 세션/HTTP 클라이언트/Playwright는 컨텍스트 매니저(`with`/`async with`)로 자원 정리.
- 디버깅 시 실시간 로그 출력(터미널은 PowerShell, `2>&1` 미사용).

## 9. 스케줄(Celery Beat)

- `crawl_sources`: 소스별 `crawl_interval_min` 주기 수집(경제/금융 전문 소스는 등록 시 `crawl_interval_min=5`로 더 짧게).
- `analyze_articles`: 신규 기사 키워드 추출·랭킹·중복제거(수집 후 연쇄).
- `generate_daily_issue`: 일 1회, 활성 키워드별 당일 단일 쟁점 생성. **base_locale 결정: `keywords.language` 값을 따른다**(en 키워드 → 영문 1차 생성 base_locale='en', ko 키워드 → 한국어 1차 생성 base_locale='ko'). 1차 생성 후 LLM 번역으로 반대 언어 변형을 `generated_article_i18n`에 적재(FR-012). `/issues` 응답은 요청 로케일 텍스트 반환(없으면 base_locale 폴백).
- `snapshot_daily_rank`: 일 1회, `article_keywords` 집계 → `keyword_daily_rank` 적재(파기 전 자산화).
- `purge_content`: `articles.content` 비움은 `generate_daily_issue`와 동일 배치(또는 직후)에 실행한다. **조건: 해당 기사의 모든 `article_seeds.keyword_id`에 대해 당일 `generated_articles`가 존재하는 경우에만 content = NULL.** 아직 리포트 미생성 seed가 있으면 비우지 않는다(03 §7).
- `purge_expired`: 일 1회, 보존주기(기본 30일) 초과 `articles`/`article_seeds`/`article_keywords` 파기(파티션이면 DROP). 설정: `config_back.json` `global.retention.article_days`.
- 생성물은 출처 누락/표절 유사도 게이트 통과 후 저장(법률 부록 A).


