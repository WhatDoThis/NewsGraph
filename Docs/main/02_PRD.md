# PRD — NewsGraph Intelligence Platform (NGIP)

- 프로젝트명: NewsGraph Intelligence Platform (NGIP)
- 작성일: 2026-06-11
- 버전: v1.7 (오픈 이슈 2번 해소 — LLM 기본 확정)
- 상태: 개발 기준 문서. 코드/구조 변경 전 `Docs/main/01_Architecture.md`와 함께 본 문서를 우선 확인한다.

> v1.7 변경 요약: §13 오픈 이슈 2번(요약 LLM 기본값)을 **해소됨**으로 표기 — 기본 Claude Sonnet 4.6, 비용 모드 Gemini Flash, DeepSeek 역외 데이터 우려로 기본 제외(정합성 패치 4번).
> v1.6 변경 요약: 외부 자료 재검증 후 요약 LLM 기본을 **Gemini 2.5 Flash → Claude Sonnet 4.6으로 변경**(저환각·문서 품질, §5.1·FR-009). Gemini 2.5→3.5 Flash는 비용 모드. 근거·비용은 `07 §6.2/§6.4`.

> v1.5 변경 요약: 요약 LLM을 Gemini 2.5 Flash(Batch API)로 확정(→v1.6에서 재결정).

> v1.4 변경 요약: 용어 정의 섹션 추가(시드/추출 키워드/키워드), 키워드-기사 언어 동일 매칭 원칙(C-1)·오픈이슈 3 해소, `articles.category` 규칙 분류 주석(FR-003), 경제 5분 주기=소스 단위 설정 명확화(FR-001), `dedup/` 도메인 승격·`shared/config/`(§7 트리), LLM 항목을 `07 §6.2` 참조로 정합(D-4), FR-009 출처 필드 `references`→`sources`.

> v1.3 변경 요약(목적: "크롤링 → 수집 → AI API로 취합 → 단일 가공 기사 제공"에 집중):
> - **후속(Deferred)으로 강등**: 주식 연관 모듈(FR-006~008), 지식 그래프 + Neo4j/Apache AGE, **임베딩 기반 의미 군집 + 별도 벡터DB(Qdrant) + Hybrid(BM25) 검색**, BERTopic/Flair/FinBERT, Prefect/Dagster, WebSocket 실시간 알림, OAuth, Kubernetes, Turborepo.
> - **유지·핵심화**: 다채널 동시 수집(C-4), 특정어 필터(C-1), 키워드 추출·랭킹(C-2, 동시출현 점수 포함), **휴리스틱(URL 정규화+제목 Jaccard) 중복제거·대표 선별** → 단일 쟁점 요약(C-3).
> - 사유: 위 강등 항목들은 단일 기사 생성이라는 목적과 상관관계가 약하거나, 현 규모에서 필요 이상의 인프라/중복 오케스트레이션이라 판단. 특히 **임베딩 군집은 리포트 품질에 필수가 아니어서** Core에서 제외하고 도입 조건(FR-005)을 명시했다.
>
> 이전 이력: v1.3(임베딩 Core 제외·휴리스틱 중복제거), v1.2(임베딩 역할 명확화·보존정책), v1.1(기술 최신화·핵심기능 정밀화·법률 부록), v1.0(초안).

## 용어 정의 (본 프로젝트 전 문서 공통)

- **시드(seed)**: `keywords` 테이블에 등록된 수집 대상 단어. 시스템이 이 단어를 기준으로 기사를 수집한다. 본 문서에서 "특정어", "특정 단어", "수집 키워드"는 모두 시드를 의미한다.
- **추출 키워드(extracted keyword)**: 수집된 기사에서 NLP로 추출된 단어/구. `article_keywords.term`에 저장된다. 시드와 다를 수 있다(시드에 없는 새로운 단어 포함).
- **키워드(keyword)**: 문맥에 따라 시드 또는 추출 키워드를 가리킬 수 있으므로, 모호할 때는 "시드" 또는 "추출 키워드"로 명시한다.

## 0. 반드시 정확히 구현되어야 하는 핵심 기능 (Must-Be-Correct)

아래 4개 기능은 본 제품의 근간이며 최우선으로 정확하게 구현한다. (이하 상세 FR과 연결)

### C-1. 특정어 포함 미국 기사 크롤링 → 데이터 수집  (→ FR-001, FR-003)
- 사전 등록된 특정 단어(또는 단어 조합)가 본문/제목에 포함된 인터넷 기사(우선순위: 미국 영문 매체)를 수집한다.
- **수집 단계에서는 한↔영 변환/번역을 수행하지 않는다.** 원문(영문) 그대로 저장하며, 번역/정규화는 후속 분석/표시 단계의 선택 사항이다.
- 매칭 판정은 원어(영문) 기준 + 등록된 동의어 배열 기준으로 수행한다.
- **언어 동일 매칭 원칙:** 매칭은 **키워드 언어와 기사 언어가 일치하는 경우에만** 수행한다. 즉 `keywords.language = 'en'`인 키워드는 `articles.language = 'en'`인 기사에서만 매칭하고, `ko` 키워드는 `ko` 기사에서만 매칭한다. 다국어 통합 매칭(en 키워드로 ko 기사 검색)은 후속 옵션(번역 매칭 또는 다국어 임베딩 도입 시).

### C-2. 키워드 추출 + 랭킹 (특정어 최우선) → 일 단위 빅데이터 축적  (→ FR-004 재정의)
- 수집된 기사군에서 키워드를 추출하고, **추출된 모든 단어에 랭킹 점수를 부여**한다.
- **특정 단어(seed word)는 항상 최상위 우선순위**로 고정하고, 나머지 키워드는 빈도·동시출현·의미가중 하이브리드 점수로 순위를 매긴다.
- 결과를 **일 단위로 누적 저장**하여 "특정 단어 + 일자별 주요 관련 키워드" 빅데이터를 축적한다. (기존 FR-003의 단순 필터 저장과 목적이 다름: 단순 보존이 아니라 키워드 랭킹 시계열 자산 구축이 목적)

### C-3. 당일 특정어 데이터의 단일 쟁점 요약  (→ FR-009 재정의)
- 당일 수집된 특정어 기사들의 내용 + 상위 키워드를 분석하여 **하나의 핵심 쟁점(single issue)으로 요약**한다.
- 요약 고정 구조: **(1) 일어난 일(What happened) → (2) 현재 상황(Current situation) → (3) 벌어질 일/전망(What will happen)**.
- 여러 토픽으로 분산 요약하지 않고, 그날 특정어를 둘러싼 "한 줄기 쟁점"으로 수렴시키는 것이 목표.

### C-4. 동시성 기반 수집 최적화  (→ FR-001, NFR-001)
- 다수 소스/질의를 **동시에** 수집할 수 있도록 비동기/워커 풀 구조로 최적화한다.
- I/O 바운드(네트워크 수집)는 `asyncio` + `httpx` 동시성, 분산 확장은 워커 풀(`Celery` 등)로 처리. CPU 바운드(NLP)는 프로세스 풀로 분리.
- **수집 단위 = 소스/질의(키워드 아님).** RSS/웹은 소스 단위로 1회 수집 후 활성 키워드 전체와 매칭하여 키워드 증가에도 크롤 부하가 늘지 않는다. 키워드 질의형 News API만 키워드별 질의를 동시 실행한다. (키워드마다 따로 크롤링 → 중복·비효율이므로 지양)
- 소스별 `crawl_interval`과 동시 실행 수(concurrency limit)를 설정으로 제어한다.

## 1. 제품 개요 (Product Overview)

NewsGraph는 등록된 **특정 키워드**(예: 'war', 'inflation', '삼성전자')가 포함된 공개 뉴스(미국 필수 + 한국 + 글로벌 주요 매체)를 **여러 소스에서 동시에 크롤링·수집**하고, 수집 기사군에서 **키워드를 추출·랭킹**하고 **중복 기사를 정리·선별**한 뒤, **AI(LLM)로 그날 그 특정어의 핵심 쟁점 1건을 가공 기사로 생성·제공**하는 시스템이다.

핵심 가치 흐름: `특정어 수집(C-1) → 키워드 랭킹(C-2) → 중복제거·대표 선별 → 단일 쟁점 요약(C-3) → 웹 제공`. 동시성 수집(C-4)으로 수집 효율을 보장한다.

## 2. 목표 사용자 (Target Users)

- Primary: 특정 키워드/이슈의 흐름을 매일 한 편의 정리된 기사로 빠르게 파악하려는 일반 독자·리서처·언론인.
- Secondary: 경제/시사 키워드(종목명 포함)를 모니터링하는 분석가·마케터.
- (후속) 시스템 확장 후 B2B 뉴스 인텔리전스 API 소비자.

> 비고: 투자 의사결정/주식 상관 분석은 **후속 확장(§9)** 으로 분리한다. 종목명도 "수집 키워드"로는 다루되, 주가 상관/예측 기능은 핵심 범위가 아니다.

## 3. 핵심 기능 요구사항 (Core Functional Requirements)

### 3.0 범위 정의 (Core vs Deferred)

| 구분 | 항목 |
| --- | --- |
| **Core (지금 구현)** | 다채널 동시 수집(FR-001), 소스 마스터(FR-002), 특정어 필터·일 저장(FR-003), 키워드 추출·랭킹(FR-004), 중복제거·대표 선별(FR-005, 휴리스틱), 단일 쟁점 요약 생성(FR-009), 웹앱(FR-010), 최소 백엔드 API(FR-011), **다국어 ko/en(FR-012)**, **기본 보안(08 가이드)** |
| **Deferred (후속, §9)** | 경제 가중·감성(FR-006), 주식 연관(FR-007/008), **회원·구독·결제 + 내 공간 + 일별 PDF 패키지 다운로드(FR-013)**, **임베딩 기반 의미 군집·벡터DB(Qdrant)·Hybrid 검색**, 지식 그래프·그래프DB, BERTopic·Flair·FinBERT, Prefect/Dagster, WebSocket 알림, OAuth, K8s, Turborepo |

> 원칙: Core는 "단일 가공 기사 제공"에 직접 기여하는 것만. Deferred는 가치는 있으나 현재 목적과 결합도가 낮거나 현 규모에 과한 기술.

### 3.1 뉴스 수집 엔진 (Crawler Engine)

**FR-001. 다채널 뉴스 크롤링 (동시성 필수 — C-4)**
- 수집 국가 범위: **미국(필수) + 한국 + 글로벌 주요(정확도 높은 Top 50급) 채널.** (실제 채널 목록은 하드코딩이 아니라 `news_sources` 테이블 데이터로 관리 — 03_DB_Architecture.md)
  - 미국(필수): AP, Reuters, CNBC, NYT, Washington Post, CNN, Fox News, NPR 등 (페이월/유료 매체는 가용 피드만)
  - 한국: 연합뉴스, KBS, 조선일보, 중앙일보, 한겨레, 매일경제/한국경제 등 + 네이버/다음 뉴스 연계
  - 글로벌 Top 50급(정확도 우선): BBC, The Guardian, Financial Times(가용 범위), Al Jazeera, DW, France24, NHK, The Japan Times, Bloomberg(가용 피드) 등 신뢰도 높은 매체 중심
- RSS Feed(Primary) → News API(Secondary: NewsAPI.org, NewsData.io, GNews, GDELT) → 직접 웹 크롤링(Tertiary: Trafilatura + Playwright, Crawl4AI 검토) 순으로 합법 채널 우선
- 수집 주기: 기본 15분. 경제/금융 전문 소스(예: Bloomberg, CNBC, MarketWatch 등)는 관리자가 등록 시 `crawl_interval_min = 5`로 설정하여 더 짧은 주기를 적용한다. 이는 **소스 단위 설정**이며, 기사 단위 `category`와 무관하다.
- **동시 수집:** 소스 단위 비동기 fetch + 워커 풀 분산. 소스별 동시성 한도와 robots.txt/ToS 준수 throttle 적용
- 다국어 처리: 수집 단계 번역 없음(C-1). 언어별(en/ko 등) NLP 모델 라우팅은 `news_sources.language` / `articles.language` 기준

**FR-002. 뉴스 소스 마스터 테이블** (`news_sources`)
- 핵심 관리 항목: id, name, url(수집 진입점), channel_type(rss/api/web), country, language, is_active, crawl_interval_min, last_crawled_at — 상세/제외 컬럼은 `03_DB_Architecture.md §2.1`
- 국가: US(필수), KR, GLOBAL 등
- 영역(economy/politics/...)은 주요 채널이 전 영역을 보도하므로 **기사 단위(`articles.category`)** 로 부여 (소스 단위 category 미사용)
- 관리자 대시보드에서 소스 CRUD 가능

**FR-003. 특정어 기반 필터링 및 일 단위 저장 (C-1)**
- 사전 등록된 특정어 세트(예: ["war", "inflation", "금리"])에 매칭되는 기사만 1차 필터 (원어 기준, 수집 단계 번역 없음)
- 저작권 리스크 최소화: 전문 전체 재게시 금지. 원문 URL + 메타데이터 + 짧은 원문 스니펫(≤200자) + 자체 요약본 형태로 저장 (법률 부록 A 참조)
- 일 단위 집계는 `articles.crawled_at` 기준. 중복 제거는 `articles.url` UNIQUE가 기본 (타 매체 신디케이션 대량 발생 시 `content_hash` 추가 — `03_DB_Architecture.md §2.3`). 날짜 파티셔닝은 데이터량 증가 시 도입
> `articles.category`는 수집 시 소스 피드의 카테고리 태그(RSS `<category>`) 또는 URL 경로 매핑으로 규칙 기반 부여한다. NLP 분류는 후속 옵션. (구현 단계: `04_Backend_Guide.md §4` 단계 2.5)

### 3.2 NLP 분석 파이프라인 (Analysis Pipeline)

**FR-004. 키워드 추출·랭킹 (C-2)**
- 키워드 추출: KeyBERT(BERT 임베딩 기반) 또는 YAKE. TF-IDF + 의미 하이브리드. (조직/인물 보강이 필요하면 spaCy NER 경량 활용 — 선택)
- **랭킹:** 추출 키워드 전체에 점수 부여. seed word는 최상위 고정, 나머지는 `빈도 + 동시출현(co-occurrence) + 의미가중` 하이브리드 점수로 정렬.
- 동시출현 점수는 키워드 간 연관 신호로 활용한다(별도 그래프DB 없이 `article_keywords` 점수에 반영). 본격 지식 그래프/그래프DB는 후속(§9).
- 결과는 `article_keywords`에 저장, 일별 랭킹은 집계 뷰(`keyword_daily_rank`)로 제공.

**FR-005. 중복제거 → 대표 기사 선별 (단일 쟁점 수렴)**
- 목적: LLM에 넣을 **입력 기사를 정리/선별**한다 — 중복(신디케이션) 제거 + 대표·고신뢰(tier) + 최신성 기준 상위 K개 선별. 깔끔한 입력 → 리포트 품질·정합성↑ + 토큰/비용↓.
- **Core 방식(임베딩 불필요):** ① URL 정규화로 정확 중복 제거 → ② 제목 Jaccard 유사도(+발행시각 근접)로 근접 중복 묶기 → ③ `tier`+최신성+매칭강도로 상위 K개 선별 → ④ LLM이 의미적 합성/쟁점 수렴을 직접 수행(현대 LLM은 다수 스니펫 종합에 강함).
- 근거: 키워드별 일일 매칭 집합은 저렴한 중복제거 후 충분히 작고, 긴 컨텍스트 LLM(1M)으로 직접 종합 가능. **임베딩 군집은 리포트 품질에 필수가 아님.**
- (후속) **임베딩 기반 의미 군집**은 다음 조건에서만 도입: 키워드당 일 기사 수가 매우 많아 선별/비용 최적화가 필요하거나, 제목 유사도가 못 잡는 의미적 중복·군집 품질이 필요하거나, 과거 아카이브 의미검색/RAG를 추가할 때. 도입 시 BGE-M3 + pgvector. 완전 RAG도 동일하게 후속(§9).

### 3.3 자동 기사 생성 및 웹앱 (Content Generation & Web App)

**FR-009. 당일 단일 쟁점 요약 기사 자동 생성 (C-3)**
- 입력: 당일 수집된 특정어 기사군(FR-005 휴리스틱 중복제거 후 tier·최신성 기준 상위 K개 선별) + 상위 랭킹 키워드
- 처리: LLM이 다수 보도 스니펫을 종합해 핵심 쟁점 1건으로 수렴. (의미 군집/중복은 LLM이 직접 처리. 입력 과대·군집 품질 이슈가 생길 때만 임베딩 군집 도입 — FR-005 후속 조건)
- 산출물 성격: 원문 재게시가 아니라 다수 보도에서 사실을 취합·재구성한 **새 종합 트렌드 리포트**.
- 출력 구조(고정): 헤드라인 → 핵심 요약(3문장) → 본문 [① 일어난 일 ② 현재 상황 ③ 전망] → 관련 키워드 태그 → **참고한 보도(Sources)**
- **출처 표기(중간 강도 + 대표 매체 축약):** 참고 기사가 많을 수 있으므로 전부 나열하지 않는다. **대표·고신뢰 매체(`news_sources.tier=1`) 위주로 상위 N개(기본 5~8)만 표시하고 나머지는 "외 N개 매체"로 축약**한다. 항목 형식 `매체명. "기사 제목". (발행일). 링크`. 문장별 `[n]` 인용 마커는 선택(기본 최소화). 이유: 출처 과밀 방지 + 트래픽 유도(Fair Use 시장영향 방어) + 검증 가능성(부록 A). 데이터는 `generated_article_sources` → `articles`/`news_sources`에서 구성.
- 요약 엔진: **Claude Sonnet 4.6 확정**(기본·품질, Batch API). 비용 모드 Gemini 2.5→3.5 Flash. 상세·근거·에스컬레이션은 `07_System_Requirements.md §6.2`
- 저작권 준수: 원문 직접 인용 금지, 다출처 사실 기반 재구성 + 출처 명시 (법률 부록 A 참조)

**FR-010. 웹앱 프론트엔드**
- 스택: Next.js (App Router) + TailwindCSS + shadcn/ui
- 핵심 사용자 흐름: **키워드 셀렉트박스 선택 → 해당 키워드의 (당일/선택일) 단일 쟁점 기사 표시 → 하단 참고한 보도(Sources) 목록(중간 강도 표기 — §FR-009)**
- 페이지(Core): 메인(오늘의 쟁점), 키워드별 기사 뷰(셀렉트박스), 특정어별 쟁점 아카이브(과거 일자), 키워드 랭킹, 관리자 패널(소스·키워드 CRUD)
- 반응형(모바일 우선), 다크모드 지원
- (후속) 의미 검색, 종목별 뉴스, 트렌드 그래프 페이지

**FR-011. 웹앱 백엔드 API (최소)**
- 스택: FastAPI (Python), RESTful API
- 인증: 관리자 보호용 **단순 인증(JWT)** 만. 일반 사용자 계정/OAuth2.0(Google/GitHub)·WebSocket 실시간 알림은 후속(§9) — 일 1회 배치 산출물 특성상 실시간 푸시 불필요

**FR-012. 다국어(i18n) — 한국어/영어 (Core)**
- **시스템이 제공하는 모든 UI/UX(페이지·메뉴·버튼·메시지·상태/오류 문구)와 콘텐츠 자료를 한국어/영어 2개 버전으로 제공**한다.
- UI 문구: 메시지 카탈로그(키-값) 기반. 로케일 전환은 상단 토글 + URL 로케일 세그먼트(`/ko`, `/en`) + 사용자 설정 저장. 기본 로케일은 `config_front.json` `global.app.default_locale`.
- 생성 콘텐츠(단일 쟁점 리포트): `ko`/`en` 두 변형을 보관·제공. 1차 생성 후 LLM 번역으로 반대 언어 변형 생성(헤드라인·요약·본문 3요소·태그). 출처 매체명/링크는 원문 유지. 상세 데이터 모델은 `03_DB_Architecture.md`.
- 로케일 인지 포맷: 날짜/숫자, 폰트 스택(한/영), 메타데이터(`lang`, `hreflang`).

**FR-013. (후속) 회원·구독 + 내 공간(저장) + 일별 PDF 패키지 다운로드**
- 흐름: **카테고리 → 키워드 선택 → 해당 리포트 열람 → "내 공간"에 저장 → 내 공간에서 일자 선택 → 저장한 (키워드 1개 이상) 리포트들을 섹션별로 취합한 PDF 다운로드(표지 포함)**.
- 권한: 열람은 정책에 따라 공개/로그인. **PDF 다운로드는 "구독 + 다운로드 패키지 구매" 사용자에게만** 허용(엔타이틀먼트 검증).
- 콘텐츠 보호: 무단 재배포 방지를 위해 PDF에 **사용자 식별 워터마크 + 메타데이터**, 서버측 생성, **만료형 서명 다운로드 URL**, 다운로드 감사 로그. 상세·위협모델·대응은 **`08_Security_Guide.md`**.
- 카테고리 = 키워드 도메인 그룹(`keywords.domain`, 현재 미생성 — 본 기능 착수 시 추가). 상세 모델·엔드포인트는 §9 및 보안 문서.

## 4. 비기능 요구사항 (Non-Functional Requirements)

- **NFR-001. 확장성**: 키워드/소스 추가 시 파이프라인 자동 확장. 모듈은 독립 패키지로 분리(uv workspace). 수집 워커는 Celery + Redis로 수평 확장.
- **NFR-002. 성능**: 일 수천~1만 건 수집·처리. 동시 수집으로 소스 증가에도 수집 시간 선형 증가 억제(C-4). 웹앱 초기 로딩 < 2초. (의미 검색 지연 목표는 검색 기능 도입 시 §9에서 정의)
- **NFR-003. 데이터 보존·자동 파기**: 원문 본문은 가공 후 즉시~수일 내 비움 / **원문 기사·임베딩·추출키워드는 30일 보관 후 자동 파기(TRUNCATE/DROP)** / 일별 키워드 랭킹·생성 기사·출처 스냅샷은 장기 보존. 상세는 `03_DB_Architecture.md §7`(권장 30일, 14일까지 단축 가능).
- **NFR-004. 법적 준수**: 원문 전문 재게시 금지(요약·팩트 기반 재구성만). robots.txt 및 각 매체 ToS 준수. 미국 Fair Use 4요소 상시 점검. 공개 뉴스만 대상(개인정보 비수집). 상세는 부록 A.
- **NFR-005. 보안**: 웹 제공 콘텐츠(생성 리포트·PDF)의 무단 재배포 억제, 인증·인가(RBAC)·엔타이틀먼트 검증, 전송/저장 암호화, OWASP Top 10 대응, 결제 PCI 위임(PSP), 다운로드 감사·이상탐지. 표준·위협모델·구현 기준은 **`08_Security_Guide.md`**.

## 5. 기술 스택 총괄 (Technology Stack)

### 5.1 Core 스택 (지금 사용)

| 레이어 | 기술 | 비고 (2026 기준) |
| --- | --- | --- |
| 크롤링 | Feedparser(RSS) + Trafilatura(본문) + Playwright(JS 필요 시만) | 합법 채널(RSS/API) 우선, 스크래핑은 최후수단 |
| 동시성 | asyncio + httpx (I/O) / 프로세스 풀 (CPU) | C-4 동시 수집 핵심 |
| 스케줄/큐 | Celery + Redis + Celery Beat | 주기 수집 + 분산 비동기 (단일 오케스트레이터) |
| 키워드/NLP | KeyBERT 또는 YAKE (+ spaCy NER 선택) | 키워드 추출·랭킹(C-2). YAKE는 임베딩 불요 |
| 중복제거 | URL 정규화 + 제목 Jaccard 유사도 (rapidfuzz) | FR-005 휴리스틱, 비용 0 |
| DB | PostgreSQL 16+ | 기사/소스/키워드. (임베딩 군집은 후속 — 그때 pgvector 추가) |
| 캐시 | Redis | 브로커 + 응답 캐시 |
| 백엔드 API | FastAPI | 비동기, 자동 문서화 |
| 프론트엔드 | Next.js (App Router) + TailwindCSS + shadcn/ui | SSR/SSG |
| LLM(요약) | **Claude Sonnet 4.6 (확정 — 기본·품질, Batch API)** | 사실 정확도·저환각(≈1.8%)·문서 작업 적합성 우선. 비용 모드는 Gemini 2.5→3.5 Flash. 에스컬레이션 Opus 4.7/Gemini 2.5 Pro. 상세·비용·근거는 `07_System_Requirements.md §6.2` |
| 인프라 | Docker Compose | 단일 컴포즈로 개발·소규모 운영 |
| 패키지 | uv workspace(Python) | Backend 패키지 독립 관리 |

> 단순화 원칙: 중복제거는 **휴리스틱(임베딩·벡터DB 불요)**, 오케스트레이션은 **Celery Beat 단일**(Prefect/Dagster 미사용). 프론트가 단일 앱이라 Turborepo 불필요. (임베딩 의미 군집이 필요해지면 pgvector 단일 통합으로 추가 — Qdrant 별도 DB는 불요)

### 5.2 Deferred 스택 (후속 — 도입 조건 충족 시)

| 기술 | 도입 조건 |
| --- | --- |
| Qdrant + Hybrid(BM25) 검색 | 사용자 의미 검색 기능을 정식 제공할 때 |
| Neo4j / PostgreSQL+Apache AGE | 엔티티 지식 그래프를 본격 구축할 때 |
| FinBERT / Flair / BERTopic | 감성·티커·토픽모델링(주식 모듈 등) 착수 시 |
| Prefect / Dagster | 파이프라인이 다단계 DAG로 복잡해질 때 |
| Kubernetes / Turborepo | 트래픽 확장 / JS 패키지 다수화 시 |
| WebSocket / OAuth2.0 | 실시간 알림 / 일반 사용자 계정 도입 시 |

## 6. 시스템 아키텍처 (High-Level)

```
DATA SOURCES   [RSS] [News APIs] [Web Crawl]            (US 필수 + KR + 글로벌)
      │
      ▼
INGESTION      Celery Beat → (async) Feed/API/Web Fetcher Workers (C-4)
      │        → Source Master / 특정어 Filter (C-1)
      ▼
PROCESSING     Keyword 추출+랭킹(KeyBERT/YAKE, C-2)
      │        → 중복제거·대표 선별(URL 정규화 + 제목 Jaccard, FR-005)
      ▼
STORAGE        PostgreSQL (articles + meta + keywords) · Redis(cache/broker)
      │
      ▼
APPLICATION    Daily Single-Issue Summarizer (LLM, C-3) · FastAPI (REST)
      │
      ▼
WEB            Next.js (오늘의 쟁점 / 쟁점 아카이브 / 키워드 랭킹 / Admin)
```

> Deferred(점선): 임베딩 의미 군집·의미 검색·Qdrant / 지식 그래프·Neo4j·AGE / 감성·주식 / WebSocket 알림 — §9.

## 7. 패키지 구조 (Backend/Frontend/Env/Docs 체계 정렬)

> 원 PRD 초안의 `newsgraph/packages·apps` 모노레포 구조를, 이미 확정한 최상위 4-폴더 규칙(`01_Architecture.md`)에 맞춰 재정렬했다. 도메인 우선 패키징 + 세분화 원칙은 그대로 유지한다.

```
NewsGraph/
├── Backend/
│   ├── shared/                  # 공통 유틸/로깅/예외/타입 + DTO (도메인 간 연결 지점)
│   │   └── config/              #   설정 로더(Env/config_back.json 로딩·검증) — 공통 기능이라 shared/ 하위
│   ├── crawler/                 # [도메인] 수집 (C-1, C-4)
│   │   ├── feeds/               #   RSS 피드 수집기
│   │   ├── apis/                #   News API 클라이언트
│   │   ├── scrapers/            #   직접 웹 스크래핑(Trafilatura/Playwright)
│   │   ├── filters/             #   특정어 필터 + 카테고리 규칙 분류
│   │   └── source_manager/      #   소스 마스터 CRUD
│   ├── nlp/                     # [도메인] 키워드 추출·랭킹 (C-2)
│   │   ├── keywords/            #   키워드 추출·랭킹(KeyBERT/YAKE)
│   │   └── ner/                 #   (선택) 경량 NER 보강
│   │   # embedding/ 는 후속(임베딩 의미 군집 도입 시) — §9
│   ├── dedup/                   # [도메인] 중복제거·URL 정규화 (FR-005) — 모델 아닌 문자열/URL 비교
│   │   ├── url_normalizer/      #   URL 정규화(정확 중복)
│   │   └── title_similarity/    #   제목 Jaccard 유사도(근접 중복)
│   ├── storage/                 # [도메인] infrastructure 세션/클라이언트 주입받아 CRUD/캐시 (Repository·캐시 래퍼)
│   │   ├── rdb/                 #   PostgreSQL(SQLAlchemy) 리포지토리
│   │   └── cache/              #   Redis 래퍼
│   ├── generator/               # [도메인] 선별 + 단일 쟁점 생성 (C-3)
│   │   ├── selector/ summarizer/ formatter/
│   ├── api/                     # [도메인] FastAPI 백엔드 (routes = 오케스트레이션)
│   │   ├── routes/ middleware/ auth/
│   ├── workers/                 # Celery 워커 (오케스트레이션: 다도메인 Service import 허용)
│   └── infrastructure/          # 외부 연결 세션/클라이언트 인스턴스 생성·관리(DB 세션 팩토리/Redis 풀/LLM 클라이언트/Playwright)
│   # (후속) graph/ · stock/ · nlp/sentiment · nlp/topics · storage/vector(Qdrant)·graph_db
├── Frontend/                    # Next.js (App Router)
│   └── src/
│       ├── app/ components/ hooks/ lib/
│       └── shared/
├── Env/                         # config_back.json, config_front.json
└── Docs/                        # main / log / report
```

- 도메인 폴더 간 직접 import 금지 → `Backend/shared/` 경유 (아키텍처 룰 준수).
- **미해결 결정 사항:** 배포 IaC(Docker/K8s/Terraform)는 현 4-폴더 체계에 자연스러운 위치가 없다. 임시로 `Env/deploy/`(또는 별도 최상위 `Infra/` 신설) 중 택1 필요 → 8.오픈 이슈로 이관.

## 8. 데이터 모델 (요약)

> 데이터 모델의 기준 문서는 **`03_DB_Architecture.md`** 이다. 효율성 우선(꼭 필요한 컬럼만, 확장 컬럼은 표 아래 언급) 원칙으로 설계.

핵심 테이블(7) + 1 집계:
- `news_sources` — 크롤링 대상 채널 마스터
- `keywords` — 수집 특정어(seed) 마스터
- `articles` — 수집 원문 기사 (`url_normalized`로 중복 식별. `embedding`은 후속 도입 시 추가)
- `article_seeds` — 기사↔매칭 특정어 (C-1 그룹핑)
- `article_keywords` — 기사↔추출 키워드+점수 (C-2 랭킹)
- `generated_articles` — 특정어×일자 단일 쟁점 가공 기사 (C-3, 로케일 독립 메타)
- `generated_article_i18n` — 가공 기사 로케일별 텍스트(ko/en headline/summary/body/tags — FR-012)
- `generated_article_sources` — 가공 기사↔원문 출처 (부록 A 법률 준수)
- (뷰) `keyword_daily_rank` — 일별 키워드 랭킹 집계

엔티티/그래프·주식·인증·수집로그 테이블은 현재 범위 밖(후속) — `03_DB_Architecture.md §6`.

## 9. 확장 방향 (Future / Deferred)

### 9.1 본문에서 후속으로 분리한 항목 (목적 정합화로 강등)
- **임베딩 의미 군집**: 휴리스틱 중복제거가 못 잡는 의미적 중복/군집 품질이 필요하거나, 키워드당 일 기사 수가 매우 많아 선별/비용 최적화가 필요할 때 BGE-M3 + pgvector 도입(FR-005 후속 조건).
- **의미 검색**: 사용자용 시맨틱 검색 API + Hybrid(Dense+BM25) + 별도 벡터DB(Qdrant).
- **지식 그래프**: 엔티티(NER) 관계 그래프 + Neo4j 또는 PostgreSQL+Apache AGE + 시각화.
- **감성/주식 연관**: FinBERT 감성, Flair 티커 NER, 종목 매핑·센티먼트 인덱스·주가 상관, 급변 알림. (투자 자문 아님 면책 — 부록 A)
- **토픽 모델링**: BERTopic 등 보조 군집(임베딩 군집으로도 부족할 때).
- **실시간/계정**: WebSocket 알림, 일반 사용자 계정 + OAuth2.0(Google/GitHub).
- **회원·구독 + 내 공간 + PDF 패키지(FR-013)**: 사용자 계정·역할(RBAC), 구독·결제(PSP 위임), 카테고리(`keywords.domain`) 도입, "내 공간" 리포트 저장(`saved_reports`), 일자×선택 키워드들을 표지 포함 PDF로 취합(`pdf_jobs`/다운로드 감사). 콘텐츠 보호(워터마크·서명 URL)·접근통제·결제·이상탐지 전반은 **`08_Security_Guide.md`**. 필요한 신규 테이블은 `03_DB_Architecture.md §6`에 후속으로 명시.
- **인프라 확장**: Kubernetes, Turborepo, Prefect/Dagster 오케스트레이션.

### 9.2 신규 확장 아이디어
- **단기**: 소셜(X/Reddit) 교차, KR/JP 크롤러 확대, Telegram/Slack 알림, 뉴스레터 파싱.
- **중기**: RAG 기반 자연어 Q&A, 이벤트 타임라인 자동 추적, 요약 모델 A/B 품질 비교.
- **장기**: B2B 뉴스 인텔리전스 API(SaaS), 멀티모달(이미지/영상, CLIP).

> 주의: RAG 기반 Q&A/요약 확장은 부록 A의 저작권 리스크(요약·축약형 RAG는 변형적 사용 인정이 어려움)를 반드시 함께 검토한다.

## 10. 참고 오픈소스 & 유사 시스템

| 프로젝트 | 설명 | URL |
| --- | --- | --- |
| GDELT Project | 전 세계 뉴스 실시간 모니터링/이벤트 데이터셋 | https://www.gdeltproject.org |
| txtai | 시맨틱 검색 + 그래프 + RAG 올인원 | https://github.com/neuml/txtai |
| Crawl4AI | LLM 친화 웹 크롤러 | https://github.com/unclecode/crawl4ai |
| FinBERT | 금융 감성 분석 모델 | https://huggingface.co/ProsusAI/finbert |
| BERTopic | 트랜스포머 토픽 모델링 | https://github.com/MaartenGr/BERTopic |
| KeyBERT | BERT 기반 키워드 추출 | https://github.com/MaartenGr/KeyBERT |
| BGE-M3 | 다국어 Hybrid 임베딩 | https://huggingface.co/BAAI/bge-m3 |
| Qwen3-Embedding | 2026 MTEB 상위 오픈 임베딩 | https://github.com/QwenLM/Qwen3-Embedding |
| awesome-rss-feeds | 국가/카테고리별 RSS 큐레이션 | https://github.com/plenaryapp/awesome-rss-feeds |
| Trafilatura | 뉴스 본문 추출 | https://trafilatura.readthedocs.io |

## 11. MVP 범위 (Minimum Viable Product)

- **Phase 1 (~4주) — 수집·랭킹 기반**: US 주요 RSS 동시 수집(C-4) → 특정어 1세트 필터(C-1) → PostgreSQL 저장 → KeyBERT/YAKE 키워드 추출·랭킹(C-2) → 휴리스틱 중복제거·대표 선별(FR-005). Next.js 기본 대시보드(수집 현황/키워드 랭킹).
- **Phase 2 (4–8주) — 단일 쟁점 제공(핵심)**: 소스 마스터 + 관리자 패널(소스·키워드 CRUD), KR/글로벌 소스 확대, **당일 단일 쟁점 요약 생성(C-3)** + 쟁점 아카이브/출처 링크.
- **Phase 3 (8–12주) — 안정화**: 요약 품질·표절 검사 게이트, 수집 모니터링, 성능 최적화, Docker Compose 운영 배포.

> 후속(§9) 기능은 Core 안정화 이후 별도 단계로 진행.

## 12. 성공 지표 (KPI)

| 지표 | 목표 | 측정 |
| --- | --- | --- |
| 일간 수집 기사 수 | 수천~1만 건 | crawled_at 일자별 count |
| 수집 동시성 효율 | 소스 N배 증가 시 수집 시간 < N배 | 수집 배치 소요시간 측정 |
| 키워드 랭킹 정합성 | seed word 항상 1위 + 상위 relevance ≥ 85% | 수동 샘플 평가 |
| 중복제거 정확도 | 신디케이션 중복 군집 정확도 ≥ 90% | 샘플 평가 |
| 단일 쟁점 요약 품질 | 구조 3요소(일어난 일/현재/전망) 충족률 100% + 사실 정합성 점검 | 규칙 + 표절/유사도 게이트 |
| 출처 링크 노출 | 생성 기사당 원문 출처 링크 100% | 자동 검증 |

## 13. 오픈 이슈 (Open Questions)

1. 배포 IaC(Docker Compose) 위치: `Env/deploy/` vs 신규 최상위 `Infra/` — 결정 필요.
2. ~~요약 LLM 기본값~~ → **해소됨(v1.6)**: 기본 = **Claude Sonnet 4.6**(품질·저환각), 비용 모드 = Gemini 2.5→3.5 Flash, 로컬 = Ollama. **DeepSeek는 역외(중국 서버) 데이터 전송 우려로 기본 제외.** 상세·근거 `07 §6.2`.
3. ~~특정어 다국어 매칭 범위~~ → **해소됨(v1.4)**: 키워드-기사 언어 동일 매칭 원칙(C-1). 다국어 통합은 후속.
4. 단일 쟁점 정의 단위: "특정어×일자 1건" 고정 vs 하루에 쟁점이 명확히 갈릴 때 예외 허용 여부.

> 해소됨(v1.6): 요약 LLM 기본 = Claude Sonnet 4.6, 비용 모드 = Gemini Flash, DeepSeek 기본 제외.
> 해소됨(v1.4): 키워드-기사 언어 동일 매칭 원칙. 다국어 통합은 후속.
> 해소됨(v1.3): 중복제거는 휴리스틱(임베딩·pgvector 불요)으로 시작 / 임베딩 의미 군집·주식·그래프·검색은 후속(§9)으로 분리.

---

## 부록 A. 법적 리스크 검토 (Legal Considerations)

> 본 부록은 개발 의사결정을 돕기 위한 정리이며 법률 자문이 아니다. 실제 운영/상업화 전 전문 변호사 검토를 권장한다. (기준: 미국 법, 2026-06 시점 동향)

### A-1. 핵심 리스크: "스크래핑 + AI 요약/RAG"는 현재 적극적으로 소송 중인 영역
- 2026-05-28 **CNN v. Perplexity AI** (S.D.N.Y., No. 1:26-cv-04427) 제소: 17,000+ 기사 무단 크롤링·복제 및 "원문과 동일/실질적으로 유사한" 출력 생성을 저작권 침해(17 U.S.C. §106)로 주장. NYT·Chicago Tribune·Dow Jones·NY Post도 유사 소송.
- 시사점: ① 입력 단계(크롤링/색인)와 ② 출력 단계(요약 생성) 모두에서 침해 주장이 제기된다. 단순 "출처 표기"만으로는 면책되지 않는다.

### A-2. Fair Use 4요소 점검 (본 제품 설계 반영)
1. **사용 목적/변형성**: 미 저작권청은 "원문을 요약·축약하는 RAG 출력은 변형적으로 인정받기 어렵다"고 본다(AP v. Meltwater, Nihon v. Comline 등 뉴스 요약 패소 사례). → 대응: 단순 축약이 아닌 **다수 출처 교차·사실 재구성 + 분석/인사이트 부가**로 변형성을 높이고, 단일 기사 재진술을 금지한다.
2. **저작물 성격**: 사실 보도는 보호가 약하나 표현/구성은 보호된다. → 사실(누가/언제/무엇)만 추출, 원문 표현 차용 금지.
3. **사용 분량**: 전문 복제 금지. 저장은 메타데이터 + 짧은 스니펫(≤200자) + 자체 요약으로 제한.
4. **시장 영향**: 원문 트래픽을 대체(substitution)하면 불리. → 출력에 **원문 링크를 명확히 노출**해 트래픽을 원매체로 유도(대체가 아닌 보완) 한다.

### A-3. 기술·계약적 준수 사항
- **robots.txt 및 매체별 ToS 준수**: 차단된 봇/경로는 접근 금지. 제3자 호스트를 통한 우회 수집 금지(CNN 소송의 핵심 쟁점).
- **RSS/공식 API 우선**: 매체가 제공하는 합법 채널(RSS, 공식 API, 라이선스)을 1순위로, 직접 스크래핑은 최후수단.
- **요금/구독 콘텐츠 제외**: 페이월(WSJ/Bloomberg 등) 본문 우회 수집 금지.
- **봇 식별/속도 제한**: User-Agent 명시, rate-limit·throttle 준수.
- **라이선스 검토**: 상업화 시 News/Media Alliance 등이 요구하는 **라이선싱(유료 계약)** 경로를 우선 고려.

### A-4. 저장/출력 정책 (제품 규칙)
- 저장: 원문 전문 영구 보관 금지. (URL + 메타 + ≤200자 스니펫 + 자체 요약)
- 생성 기사: 원문 직접 인용 금지, 다출처 기반 재구성, 출처·원문 링크 필수, 자동 표절/유사도 검사(생성물 vs 원문) 게이트 적용 권장.
- 면책 고지: 주식 관련 출력은 "정보 제공이며 투자 자문 아님" 명시.

### A-5. 개인정보/기타
- 공개 뉴스 기사만 대상 → GDPR/개인정보 직접 수집은 원칙적 비해당. 단, 기사 내 개인 식별정보 2차 가공·프로파일링 시 별도 검토.
- 모델/데이터셋 라이선스 준수: BGE-M3(MIT), Qwen3-Embedding(Apache 2.0), FinBERT 등 각 라이선스 확인.

> 결론: 본 제품은 **합법 수집 채널 우선 + 최소 저장 + 다출처 변형적 재구성 + 원문 트래픽 유도 + 면책 고지**를 설계 기본값으로 채택하여 리스크를 낮춘다. 상업적 확장(B2B API 등) 시점에는 **콘텐츠 라이선스 계약**을 전제로 한다.






