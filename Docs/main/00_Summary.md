# NewsGraph — 시스템 한눈에 보기

> 내부 참고용. 2026-06-15 기준. 상세는 Docs/main/ 참조.

---

## 한 줄 요약

**등록한 키워드가 포함된 뉴스를 매일 자동 수집 → 키워드 분석 → AI가 "오늘 이 키워드의 핵심 쟁점" 1편으로 정리해주는 웹앱.**

---

## 전체 흐름

    ① 수집 → ② 필터+분류 → ③ 분석 → ④ 정리 → ⑤ 생성 → ⑥ 제공

### ① 수집 (Crawler)

- RSS, News API(NewsAPI.org·GDELT 등), 직접 크롤링 3채널로 뉴스 수집
- **미국 필수** + 한국 + 글로벌 주요 매체
- 소스는 DB 마스터 테이블로 관리 (관리자가 추가/삭제, tier 1=대표 2=일반)
- 소스 단위 비동기 동시 수집 — 키워드가 늘어도 수집 부하 안 늘어남
- 주기: 기본 15분, 경제 전문 소스는 관리자가 5분으로 설정 (소스 단위)

### ② 필터 + 분류

- 미리 등록한 **시드**(예: "war", "inflation")가 제목/본문에 포함된 기사만 통과
- **언어 동일 매칭**: en 시드는 en 기사에서만, ko 시드는 ko 기사에서만 매칭 (수집 단계 번역 없음)
- 카테고리(economy/politics/…)는 RSS 태그·URL 패턴으로 규칙 분류

### ③ 분석 (NLP)

- **키워드 추출·랭킹**: KeyBERT/YAKE로 기사마다 키워드 추출
- 빈도 + 동시출현 + 의미 점수 하이브리드 랭킹. 시드는 항상 1위 고정
- 추출 term은 lowercase + trim 정규화 후 저장
- 일별 랭킹 영구 저장 → 시계열 빅데이터 축적

### ④ 정리 (중복제거 + 선별)

- **중복제거** (dedup/ 도메인): URL 정규화(정확 중복) + 제목 Jaccard ≥ 0.45(근접 중복) — 임베딩 안 씀, 비용 0
- **입력 선별** (generator/selector/): 중복 제거된 기사 중 tier(1 우선) → 최신순 → 매칭수 기준 상위 K개(기본 15)만 AI에 전달
- dedup = "같은 뉴스 걸러내기", selector = "좋은 뉴스 고르기" — 순차 실행, 책임 분리

### ⑤ 생성 (AI 요약)

- 일 1회, 시드별 **단일 쟁점 리포트 1편** 자동 생성
- 고정 구조: **일어난 일 → 현재 상황 → 전망**
- 원문 직접 인용 금지, 다출처 팩트 기반 재구성 + 출처 링크 필수
- ko/en 이중 생성: base_locale(= keywords.language) 1차 생성 후 LLM 번역

### ⑥ 제공 (웹앱)

- **핵심 UX**: 카테고리(domain) 필터 → 키워드 선택 → 오늘의 쟁점 기사 → 하단 참고한 보도(Sources)
- 참고한 보도: 대표 매체(tier 1) 5~8개 + "외 N개 매체" 축약
- 과거 일자 아카이브, 키워드 랭킹(시드 선택 후 해당 맥락 TOP N)
- ko/en 언어 토글 (전체 UI + 콘텐츠)

---

## 주요 페이지

| 페이지 | 하는 일 |
|---|---|
| 홈 | 카테고리 → 키워드 셀렉트 → 당일 쟁점 표시 |
| 기사 뷰 | 특정 키워드·일자의 쟁점 + Sources |
| 아카이브 | 키워드별 과거 쟁점 목록 |
| 랭킹 | 시드 선택 후 해당 맥락 일별 추출 키워드 TOP N |
| 관리자 | 소스(+tier)·키워드(+domain) CRUD (JWT 보호) |

---

## 기술 스택 (Core)

| 영역 | 기술 |
|---|---|
| 수집 | Feedparser + Trafilatura + httpx(async) + Playwright(JS 필요 시) |
| 스케줄/큐 | Celery + Redis + Celery Beat |
| NLP | KeyBERT 또는 YAKE |
| 중복제거 | URL 정규화 + rapidfuzz(Jaccard) |
| DB | PostgreSQL 16 |
| 백엔드 | FastAPI (Python 3.12) |
| 프론트 | Next.js + TailwindCSS + shadcn/ui + next-intl |
| **LLM** | **Claude Sonnet 4.6 (확정)** — Anthropic Batch API |
| 인프라 | Docker Compose |

---

## LLM 확정: Claude Sonnet 4.6

### 선택 근거

| 기준 | 판단 |
|---|---|
| **환각률** | ≈1.8% (Gemini Flash 3~9% 대비 최저). 스니펫만 입력하는 구조라 저환각이 핵심 |
| **지시 준수** | 고정 3요소 구조·격식 톤 유지력 최상위 ("시니어 에디터"급) |
| **컨텍스트** | 1M 토큰. 입력 ~8K로 캡하므로 Flash의 1M 이점 무의미 |
| **한국 서비스** | Anthropic API — 제약 없음. 중국 서버 이슈 없음 |
| **배치 가격** | 입력 $1.50/1M, 출력 $7.50/1M. 캐싱 시 고정 지시문 90%↓ |
| **모델 수명** | 2026-02 출시, active. (cf. gemini-2.5-flash는 2026-10-16 종료) |

### 비용 산정 (Batch API, ko/en ×1.5 반영)

| 시드 수 | Claude Sonnet 4.6 | (비용 모드) Gemini Flash |
|---|---|---|
| 10개 | ~$9/월 (캐싱 시 ~$7) | ~$1/월 |
| 50개 | ~$44/월 (캐싱 시 ~$30) | ~$6/월 |

### 운영 방식

    기본(확정)     = Claude Sonnet 4.6 (Batch + 프롬프트 캐싱)
    비용 모드(옵션) = Gemini 3.5 Flash (시드 수백+ 또는 비핵심 키워드)
    에스컬레이션    = Claude Opus 4.7 또는 Gemini 2.5 Pro (품질 게이트 미달분만)

### DeepSeek을 선택하지 않은 이유

- API 자체는 한국에서 접근 가능 (2025.04 앱 재개)
- 단, **모든 입력 데이터가 중국 서버에 저장·처리** (개인정보처리방침 명시)
- 가격 차이(월 $30 수준)가 사소하여 리스크 감수 이유 없음

---

## 패키지 구조 (Backend/)

    shared/              공통 유틸·DTO + config/(설정 로더)
    crawler/             수집 (feeds/apis/scrapers/filters/source_manager)
    nlp/                 키워드 추출·랭킹 (keywords/ + ner/ 선택)
    dedup/               중복제거 (url_normalizer/ + title_similarity/) — NLP 아닌 문자열 비교
    generator/           선별 + 쟁점 생성 (selector/summarizer/formatter)
    storage/             Repository·캐시 래퍼 (infrastructure 세션 주입받아 CRUD)
    api/                 FastAPI (routes = 오케스트레이션, 다도메인 import 허용)
    workers/             Celery 태스크 (오케스트레이션, 다도메인 import 허용)
    infrastructure/      외부 연결 세션/클라이언트 생성·관리

    규칙: 도메인 간 직접 import 금지 → shared/ DTO 경유
    예외: workers/와 api/routes/만 오케스트레이션으로 다도메인 Service import 허용

---

## DB 핵심 테이블

    news_sources              뉴스 채널 마스터 (tier: 1=대표, 2=일반)
    keywords                  시드 마스터 (domain: economy/politics/tech/world, NULL→'general' 표시)
    articles                  수집 기사 (30일 보관 후 파기)
    article_seeds             기사 ↔ 매칭 시드 (M:N)
    article_keywords          기사 ↔ 추출 키워드+점수 (term: lowercase+trim 정규화)
    generated_articles        시드×일자별 가공 기사 (base_locale = keywords.language, 영구 보존)
    generated_article_i18n    가공 기사 ko/en 텍스트 (headline/summary/body/tags)
    generated_article_sources 가공 기사 출처 스냅샷 (is_primary로 대표 매체 표시, 영구 보존)
    keyword_daily_rank        일별 키워드 랭킹 (seed별 집계, 영구 보존)

---

## 데이터 보존 정책

| 데이터 | 보존 | 사유 |
|---|---|---|
| 원문 본문(content) | 모든 seed 리포트 생성 완료 후 즉시 비움 | 저작권 리스크 최소화 |
| 기사 메타·추출 키워드 | 30일 후 자동 파기 | 재처리 버퍼 + 저장 절감 |
| 일별 랭킹 | **영구 보존** | 시계열 빅데이터 자산 |
| 가공 기사 + i18n + 출처 | **영구 보존** | 제품 산출물 |

---

## 스토리지 산정 (30일 보존 기준)

| 구분 | 내용 | 크기 |
|---|---|---|
| 원문계 (30일 윈도우) | 10,000건/일 × 30일 × ~6KB | **상시 ~2GB로 수렴** (누적 아님) |
| 가공·집계 (장기 누적) | 리포트 ko/en + 출처 + 랭킹 | **연간 ~0.3GB** |
| **총 DB 상시 점유** | | **수 GB** |

→ Docker 이미지·OS·WAL·로그 포함해도 **100GB SSD면 수년 운영 가능**

---

## 권장 서버 스펙

| 티어 | CPU | RAM | SSD | GPU | 용도 |
|---|---|---|---|---|---|
| T0 (개발) | 2~4코어 | 8~16GB | 50GB | 없음 | 로컬 개발·테스트 |
| **T1 (운영, ★권장)** | **4~8코어** | **16~24GB** | **100GB NVMe** | **없음** | 단일 서버 프로덕션 |

---

## 총 운영 비용 요약

| 항목 | 시드 10개 | 시드 50개 |
|---|---|---|
| 서버 (T1, VPS) | $20~50/월 | $20~50/월 |
| AI - Claude Sonnet Batch (캐싱 적용) | ~$7/월 | ~$30/월 |
| AI - ko/en 번역 (동일 모델, 위에 포함) | (포함) | (포함) |
| 임베딩 | $0 | $0 |
| **합계** | **~$27~57/월** | **~$50~80/월** |

비용 모드(Gemini Flash)로 전환 시: 시드 50개 합계 **~$26~56/월**

---

## 저작권 원칙

- 원문 전문 재게시 금지
- 다출처 팩트 재구성 + 출처 링크 필수
- RSS/API 우선, robots.txt 준수
- 페이월 우회 금지

---

## 후속 확장 (추후 선택 및 고려사항)

- 회원·구독·내 공간·PDF 다운로드
- 임베딩 의미 군집 (pgvector, 기사량 폭증 시만)
- 감성 분석·주식 연관
- 지식 그래프 (엔티티 관계 탐색)
- 의미 검색 / RAG
- 소셜 미디어 통합 (X, Reddit)
- 실시간 알림 (Telegram/Slack)
- 인프라 확장 (K8s, Prefect/Dagster)
