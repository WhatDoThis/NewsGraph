# Log

## Log Index
18. 2026-06-25 Git 초기화 + 프로토타입 환경설정 + 제작가이드(report 01) 작성
17. 2026-06-25 동시 쓰기·트랜잭션 정책 반영(04 §5.1, 03 §2.3)
16. 2026-06-15 정합성 패치 7건(04 LLM표·오픈이슈2·domain NULL 규칙 등)
15. 2026-06-15 외부 자료 재검증 후 요약 LLM 재결정 = Claude Sonnet 4.6(02·07)
14. 2026-06-15 요약 LLM = Gemini 2.5 Flash 확정 + T1 하드웨어 우하향(02·07)
13. 2026-06-15 문서 정합성 정밀 수정(A~D 20건) + 전 문서 버전 +0.1 + 07 스펙 재정립
12. 2026-06-12 보안 가이드(08) 신설 + 다국어(ko/en) i18n + 내 공간/PDF 확장 기획
11. 2026-06-12 임베딩 Core 제외(휴리스틱 중복제거 채택) + 용어 설명 반영
10. 2026-06-12 LLM 선택지 확대(DeepSeek 등)·참고 OSS·임베딩/RAG 역할 명확화
9. 2026-06-12 원문 30일 자동파기 보존정책 + AI/임베딩 비용 산정(07 §6) 추가
8. 2026-06-12 출처 대표매체 축약 정책 + 시스템 권장사양 문서(07) 작성
7. 2026-06-12 출처 표기 강도 중간으로 조정 (새 종합 리포트 성격 반영)
6. 2026-06-12 의도 재검증 + 백엔드/프론트엔드/UIUX 가이드(04~06) 작성
5. 2026-06-12 PRD v1.2 목적 정합화 (과잉/이탈 기술 후속 분리)
4. 2026-06-12 DB 아키텍처 문서 신설 + 소스 범위 다국가 확장
3. 2026-06-11 PRD 본문 작성 (NGIP, 기술 최신화·핵심기능 정밀화·법률 부록)
2. 2026-06-11 Env 설정 구조 및 아키텍처 룰/PRD 스캐폴드 작성
1. 2026-06-11 프로젝트 기본 폴더 구조 생성

## Log Body

18. 2026-06-25 Git 초기화 + 프로토타입 환경설정 + 제작가이드(report 01) 작성
Purpose: 1차 핵심 기능(크롤링+데이터수집) 단위 모듈 제작을 위한 저장소·환경 세팅과, 새 채팅 단독으로 1차 개발이 가능한 실행 가이드 문서 작성
Changes:
- 프로젝트 루트에 git init(브랜치 main) + 리모트 origin=https://github.com/WhatDoThis/NewsGraph.git 설정(홈 디렉터리 상위 repo와 분리)
- .gitignore 신설: 실제 설정(Env/config_back.json·config_front.json)·시크릿·Python/Node/로그/OS 캐시 제외
- config example 신설: Env/config_back.example.json(DB host=115.68.227.200·db=news_data·user=news, password 공란 + crawler 옵션), Env/config_front.example.json(TestPage 섹션). 원본은 .gitignore
- Docs/report/00_ReportIndex.md 신설(report 인덱스), 01_Prototype_Crawl_Collect_Guide.md 신설: 1차 범위/DoD, DB 구축 전부 명령어(유저·DB·pg_hba·테이블4개·시드), 백엔드(FastAPI 동기수집: config/세션/모델/repo upsert/RSS수집/키워드매칭/3 API/main), 프론트 TestPage(정적 HTML+JS), E2E·에이전트 분할·체크리스트
- .cursor/rules/newsgraph-project.mdc 신설(프로젝트 공통 룰, alwaysApply), 루트 README.md 신설, Backend/README.md·Frontend/TestPage/README.md 스텁
Changed files: .gitignore, README.md, Env/config_back.example.json, Env/config_front.example.json, Docs/report/00_ReportIndex.md, Docs/report/01_Prototype_Crawl_Collect_Guide.md, .cursor/rules/newsgraph-project.mdc, Backend/README.md, Frontend/TestPage/README.md, Docs/log/log.md

17. 2026-06-25 동시 쓰기·트랜잭션 정책 반영(04 §5.1, 03 §2.3)
Purpose: 비동기 다중 워커가 동일 테이블에 동시 쓰기할 때의 트랜잭션 안전 규칙을 정식 문서화
Changes:
- 04 §5.1 신설: 멱등 upsert(`ON CONFLICT`, check-then-insert 금지), fetch/parse는 트랜잭션 밖+짧은 쓰기 트랜잭션, 커넥션 풀 정합(PgBouncer), 세션 수명, 데드락/직렬화 백오프 재시도, 기본 READ COMMITTED. PostgreSQL 전제 + SQLite 프로토타입 단서(WAL+단일 writer)
- 03 §2.3 중복제거 정책에 동시 수집 시 멱등 upsert 한 줄 추가(04 §5.1 교차참조)
- 버전: 03 v1.4, 04 v1.3
Changed files: Docs/main/03_DB_Architecture.md, Docs/main/04_Backend_Guide.md, Docs/log/log.md

16. 2026-06-15 정합성 패치 7건(04 LLM표·오픈이슈2·domain NULL 규칙 등)
Purpose: 전체 문서 재검토에서 발견된 잔여/신규 불일치 7건을 정밀 수정
Changes:
- 1) 04 §2 기술스택 LLM 항목 "OpenAI 호환" → Claude Sonnet 4.6(Anthropic, Batch)/Gemini Flash 비용모드/Ollama로 갱신
- 2) 07 §8 Sonnet 비용을 "캐싱 미적용 $44 / 적용 ~$30, 합계 월 $50~80"으로 명확화
- 3) 07 §3(B) 가공·집계 1건을 generated_articles+generated_article_i18n(ko/en)+generated_article_sources로 분해 명시
- 4) 02 §13 오픈이슈 2번 해소 표기(기본 Sonnet 4.6, DeepSeek 역외 우려 제외)
- 5) 05 §5 API 응답 필드 기준(04 §6.1, 출처 필드 sources) 한 줄 명시
- 6) 08 §9 pdf_downloads keyword_ids → generated_article_ids 정정(saved_reports 기준)
- 7) domain 규칙 통일: 미분류는 NULL 저장, 'general'은 프론트 표시 전용 — 03 §2.2 / 04 §6.2 반영(06은 기존대로 일치)
- 버전: 02 v1.7, 03 v1.3, 04 v1.2, 05 v1.2, 07 v1.4, 08 v1.2
Changed files: Docs/main/02_PRD.md, 03_DB_Architecture.md, 04_Backend_Guide.md, 05_Frontend_Guide.md, 07_System_Requirements.md, 08_Security_Guide.md, Docs/log/log.md

15. 2026-06-15 외부 자료 재검증 후 요약 LLM 재결정 = Claude Sonnet 4.6(02·07)
Purpose: Gemini↔Claude를 예상 토큰량·비용·리포트 품질·문서 작업 적합성 기준으로 외부 공개자료(ai.google.dev 공식 가격/deprecation, llm-stats·tokenmix·apicents)로 재검증해 최종 모델 확정
Changes:
- 재결정: 요약 LLM 기본을 Gemini 2.5 Flash → **Claude Sonnet 4.6**(품질·저환각)로 변경. Gemini 2.5→3.5 Flash는 비용 모드/폴백
- 근거: 환각률 Sonnet ≈1.8%(법률 1.2%) vs Gemini Flash 3~9%, 스니펫만 입력하는 제품 특성상 저환각 중요 / 문서 작업(고정 3요소·격식·지시준수) Claude 우위 / 컨텍스트는 8K 캡이라 1M 이점 무의미 / 비용 차 ~$37월로 사소 / `gemini-2.5-flash` 2026-10-16 종료(후속 3.5 Flash)
- 비용 재산정(공식 배치가 Sonnet $1.50/$7.50, Flash $0.15/$1.25, 8K+1K, ko/en ×1.5): 시드 50개 월 Sonnet ≈ $30~44 / Flash ≈ $5.5. 총 운영비 서버($20~50)+AI → Sonnet 합계 $50~95
- 07 §6.2 비교표를 표준/배치가 2단으로 갱신, §6.4 배치 기준·ko/en 반영, §6.5·§8·§1 재작성. DeepSeek는 역외 데이터 우려로 기본 제외 명시
- 버전: 02 v1.5→v1.6, 07 v1.2→v1.3
Changed files: Docs/main/02_PRD.md, Docs/main/07_System_Requirements.md, Docs/log/log.md

14. 2026-06-15 요약 LLM = Gemini 2.5 Flash 확정 + T1 하드웨어 우하향(02·07)
Purpose: 가격/한국 서비스 안정성/컨텍스트 검토 결과 요약 LLM을 확정하고, 클라우드 LLM 확정에 맞춰 서버 스펙을 현실화
Changes:
- 02 §5.1·FR-009: 요약 LLM = Gemini 2.5 Flash(Batch API) 확정. 에스컬레이션 Flash→Pro→Sonnet. 버전 v1.4→v1.5
- 07 §6.2: 확정 모델·선택 근거(한국 제약 없음/1M ctx/Batch/무료티어)·에스컬레이션 경로 추가. 팩트 정확도 벤치마크는 단정 대신 "자체 샘플 평가로 검증"으로 보수 표기
- 07 §1·§6.5·§8: 비용을 Gemini Flash Batch 기준으로 갱신(시드 50개 단일 ≈ $3.5, ko/en ≈ $5)
- 07 §4: 로컬 LLM 미사용 전제로 T1 RAM 32→16~24GB·CPU 8→4~8코어 우하향, T0 8~16GB 정합, T2를 후속으로 표기. 총 운영비 시드 50개 ≈ 월 $25~55(§8)
- 버전: 02 v1.5, 07 v1.2
Reflected/Not: 사용자 제안 대부분 반영. 단 벤치마크 수치(79.9%/68.9%)는 출처·버전 편차로 검증 불가하여 canonical 단정 표기 회피. 별도 "한눈에 보기" md는 미생성(기존 문서 업데이트로 충분, 신규 파일 미요청)
Changed files: Docs/main/02_PRD.md, Docs/main/07_System_Requirements.md, Docs/log/log.md

13. 2026-06-15 문서 정합성 정밀 수정(A~D 20건) + 전 문서 버전 +0.1 + 07 스펙 재정립
Purpose: 문서 간 모순/누락 정밀 수정 및 상호참조 일치, 보존정책·다국어를 반영한 07 시스템 스펙 재정립
Changes:
- A 구조: infrastructure(연결 생성)↔storage(주입받아 CRUD) 경계·한줄요약, config/→shared/config/ 통일, workers·api/routes 오케스트레이션 import 예외, dedup/ 도메인 승격(nlp에서 분리) — 01 §2/§3, 02 §7, 04 §3
- B 데이터: articles.category 규칙분류(2.5단계) 주입, 관리자 tier 등록경로, keyword_daily_rank 집계 SQL을 seed 조인 기준 교체, article_keywords.term lowercase+trim 정규화, base_locale=keywords.language — 02/03/04/06
- C 정합: 키워드-기사 언어 동일 매칭(오픈이슈3 해소), 경제 5분=소스단위 설정, dedup↔selector 책임표, articles.content 비움=모든 seed 리포트 생성완료 후, keywords.domain Core 승격, 랭킹 페이지 seed 선택 기반 — 02/03/04/05/06
- D 표준: 01에 문서 인덱스(§0), 02에 용어정의(시드/추출키워드/키워드)+타문서 참조 한줄, references→sources/ReferenceList→SourceList 통일, LLM 목록을 07 §6.2 참조로 정합 — 01/02/04/05/06
- 버전 +0.1 및 상단 변경요약: 01 v1.1, 02 v1.4, 03 v1.2, 04 v1.1, 05 v1.1, 06 v1.1, 07 v1.1, 08 v1.1
- 07 스펙 재정립: 보존정책 반영(원문계 30일 윈도우 상시 ~2GB 평형 + 가공·집계 연 ~0.3GB → DB 수 GB, SSD 200GB→100GB), 다국어 번역패스 비용 ×~1.5(50키워드 Sonnet 월 ≈ $89/DeepSeek ≈ $3)
Changed files: Docs/main/01_Architecture.md, 02_PRD.md, 03_DB_Architecture.md, 04_Backend_Guide.md, 05_Frontend_Guide.md, 06_UIUX.md, 07_System_Requirements.md, 08_Security_Guide.md, Docs/log/log.md

12. 2026-06-12 보안 가이드(08) 신설 + 다국어(ko/en) i18n + 내 공간/PDF 확장 기획
Purpose: 웹 제공 콘텐츠 무단 재배포 억제·접근/해킹 대비 보안 체계 정립, 전체 UI/콘텐츠 ko/en 이중언어 구현 계획, 내 공간 저장→일별 PDF 다운로드(구독+패키지) 확장 기획 반영
Changes:
- 08_Security_Guide.md 신설: 위협모델, 콘텐츠 보안(PDF 워터마크·서명 만료 URL·다운로드 감사, "절대 복제 불가 아님" 명시), 접근(RBAC·엔타이틀먼트·IDOR), 앱(OWASP·SSRF 크롤러), 인프라(TLS/헤더/시크릿), 결제(PSP 위임·웹훅 검증), 감사·이상탐지, 신규 테이블/설정 키, 단계별 적용표
- PRD: FR-012(다국어 ko/en, Core)·FR-013(회원·구독·내 공간·PDF, 후속)·NFR-005(보안) 추가, §3.0 범위표·§9 후속·§8 데이터모델 정합
- 03 DB: generated_articles→로케일 독립 메타 + generated_article_i18n(ko/en 텍스트) 신설, ER/헤더 갱신, §6에 FR-013 신규 테이블(users/subscriptions/saved_reports/pdf_downloads/keywords.domain) 후속 명시
- 05 프론트: next-intl 기반 app/[locale] 라우팅·messages 카탈로그·LocaleSwitch, §6.1 i18n 구현 계획·§6.2 내 공간/PDF(후속), 디렉터리 갱신
- 06 UIUX: 상단바 카테고리/KO-EN 토글·내 공간, §4.5 내 공간/PDF 와이어프레임, §9 다국어 규칙, 설계목표 이중언어 추가
- 04 백엔드: /issues 로케일 인지(?locale/Accept-Language) + generate_daily_issue 번역 변형 적재
- config_front.json: global.app.supported_locales=["ko","en"] 추가
Changed files: Docs/main/08_Security_Guide.md, Docs/main/02_PRD.md, Docs/main/03_DB_Architecture.md, Docs/main/04_Backend_Guide.md, Docs/main/05_Frontend_Guide.md, Docs/main/06_UIUX.md, Env/config_front.json, Docs/log/log.md

11. 2026-06-12 임베딩 Core 제외(휴리스틱 중복제거 채택) + 용어 설명 반영
Purpose: "잘 취합·정리된 리포트 생성"에 임베딩이 필수가 아님을 재분석 → Core에서 제외하고 휴리스틱 중복제거로 단순화. 도입 트리거 명시
Changes:
- 판단: 리포트 품질은 소스 선별(tier·최신성)+LLM 종합에서 나옴. 의미 군집은 LLM이 직접 수행. 임베딩은 후속 최적화로 강등(courier 사례로 검증)
- PRD: §1/§3.0/§5/§6/§8/§9/v1.3 요약·미결 정합. FR-005를 "휴리스틱(URL 정규화+제목 Jaccard) 중복제거·대표 선별" Core로 재정의, 임베딩 의미 군집은 도입 조건 명시 후속
- 03 DB: articles.embedding 제거→후속, url_normalized 추가, ivfflat 인덱스 후속, 파이프라인/보존표/6장 정합. (7개+1집계)
- 04 백엔드: 기술표(중복제거 rapidfuzz)·패키지(nlp/dedup, generator/selector)·플로우·스케줄러 임베딩 제거
- 07 사양: 스토리지 재산정(기사당 ≈5~6KB, 5천/일 ≈11GB/년), analyze 워커 RAM 하향, §6.1 임베딩=후속 옵션+도입 트리거, §6.5/§8 휴리스틱($0) 기준 재정리
Changed files: Docs/main/02_PRD.md, Docs/main/03_DB_Architecture.md, Docs/main/04_Backend_Guide.md, Docs/main/07_System_Requirements.md, Docs/log/log.md

10. 2026-06-12 LLM 선택지 확대(DeepSeek 등)·참고 OSS·임베딩/RAG 역할 명확화
Purpose: 품질↔비용 균형 선택지 확대 및 임베딩/RAG의 정확한 역할·필요성 정리(사용자 질의 대응)
Changes:
- 07 §6.2 리포트 LLM 교차 제공사 표 확대: DeepSeek V3.2($0.14/$0.28, 오픈웨이트), Gemini Flash/Flash-Lite, GPT-5 mini, Grok 4.1 Fast 추가
- 07 §6.4 비용표에 DeepSeek/Gemini Flash 행 추가(키워드 50개 DeepSeek 월 ≈ $2)
- 07 §6.5 비용 전략(2패스 escalation, 오픈웨이트 자체호스팅), §6.6 참고 OSS(sembr/courier/sluice/news-digest-llm, RSSHub) 추가
- 07 §6.1 휴리스틱 우선 중복제거(임베딩 없이 URL+제목 Jaccard) + 임베딩 모델 선택지 보강
- PRD FR-005 재정의: 임베딩=LLM 입력 기사 선별(경량 선별, 완전 RAG 아님), 휴리스틱→임베딩 단계 도입, 완전 RAG는 후속
- 04: 키워드 랭킹 영속 적재 표현 정합화 + 중복제거 휴리스틱 우선/임베딩 역할 주석
Changed files: Docs/main/07_System_Requirements.md, Docs/main/02_PRD.md, Docs/main/04_Backend_Guide.md, Docs/log/log.md

9. 2026-06-12 원문 30일 자동파기 보존정책 + AI/임베딩 비용 산정(07 §6) 추가
Purpose: 원문 보관주기 설계(권장 30일 자동 파기)와 AI/임베딩 모델 선택·비용 산정 정리
Changes:
- 보존정책: 03 §7 신설(원문 본문 즉시 비움, 기사/임베딩/추출키워드 30일 후 파기, 랭킹·생성기사·출처 장기보존). 30일 권장(14일까지 단축 가능)
- 원문 파기와 양립: generated_article_sources를 출처 스냅샷(source_name/title/url/published_at/is_primary)으로 비정규화, keyword_daily_rank를 뷰→영속 테이블로 전환
- 02 NFR-003, 04 스케줄러(snapshot_daily_rank/purge_expired), config_back.json global.retention.article_days=30 반영
- AI 가격 확인(웹): Gemini 임베딩 무료티어 사실(RPD제한+데이터사용), 유료 $0.15/1M(배치 $0.075); Claude Sonnet 4.6 $3/$15·Haiku 4.5 $1/$5·Opus 4.8 $5/$25
- 07 §6 신설: 임베딩/리포트 LLM 선택, 토큰 가정, 건당·월 비용 추정(키워드 50개 Sonnet ≈ 월 $59), 권장 조합·절감. §5/§7/§8 정합
Changed files: Docs/main/03_DB_Architecture.md, Docs/main/02_PRD.md, Docs/main/04_Backend_Guide.md, Docs/main/07_System_Requirements.md, Env/config_back.json, Docs/log/log.md

8. 2026-06-12 출처 대표매체 축약 정책 + 시스템 권장사양 문서(07) 작성
Purpose: 출처 과밀 방지(대표·고신뢰 매체 + "외 N개 매체") 및 시스템/서버 환경 요구사항 정리
Changes:
- DB 03 §2.1: news_sources에 tier(SMALLINT, 1=대표/고신뢰) 컬럼 추가 — 출처 대표 매체 선별 기준
- PRD FR-009 / 04 references 응답({items,shown,sources_total}) / 05 ReferenceList / 06 와이어프레임·§5: 대표 매체 상위 N개 + "외 N개 매체" 축약 정책 반영
- Docs/main/07_System_Requirements.md 신설: 워크로드 가정, 컴포넌트별 자원, 스토리지 증가 추정(약 22~44GB/년), 권장사양 T0/T1/T2, 네트워크·LLM 비용 개략, 확장 고려
Changed files: Docs/main/03_DB_Architecture.md, Docs/main/02_PRD.md, Docs/main/04_Backend_Guide.md, Docs/main/05_Frontend_Guide.md, Docs/main/06_UIUX.md, Docs/main/07_System_Requirements.md, Docs/log/log.md

7. 2026-06-12 출처 표기 강도 중간으로 조정 (새 종합 리포트 성격 반영)
Purpose: 산출물이 원문 재게시가 아닌 새 종합 트렌드 리포트임을 반영해, 출처는 유지하되 문장별 학술 인용은 선택화(중간 강도)
Changes:
- PRD FR-009: '참고한 보도(Sources)' 목록+링크 유지, 문장별 [n] 마커는 선택. 새 종합 리포트 성격 명시
- 04: references[] 형식에서 인용번호 n 제거, 인용 마커 선택 명시
- 05: IssueArticle/ReferenceList 설명을 중간 강도로 수정
- 06: 와이어프레임 인용마커 제거, §5 출처 규칙을 중간 강도로 재작성, §1 목표 문구 조정
Changed files: Docs/main/02_PRD.md, Docs/main/04_Backend_Guide.md, Docs/main/05_Frontend_Guide.md, Docs/main/06_UIUX.md, Docs/log/log.md

6. 2026-06-12 의도 재검증 + 백엔드/프론트엔드/UIUX 가이드(04~06) 작성
Purpose: 사용자 의도(키워드 수집→단일 쟁점 기사→출처 표기→키워드 셀렉트 제공) 정합성 검증 후 개발 가이드 3종 작성
Changes:
- PRD 보정: FR-009 참고 출처 논문 레퍼런스 형식, FR-010 키워드 셀렉트 흐름, C-4 수집 단위=소스/질의(키워드 증가에도 크롤 부하 불변) 명확화
- Docs/main/04_Backend_Guide.md 작성: 역할/스택/패키지/파이프라인/동시성/REST API 명세/설정·에러·스케줄
- Docs/main/05_Frontend_Guide.md 작성: 스택/디렉터리/라우트·페이지/API 연동/컴포넌트/UX 기준
- Docs/main/06_UIUX.md 작성: 참고 시스템(Techmeme/Memeorandum/Ground News/Google News) 분석, IA·와이어프레임, References 표기 규칙, 디자인 토큰·접근성, 컴포넌트↔API 매핑
Changed files: Docs/main/02_PRD.md, Docs/main/04_Backend_Guide.md, Docs/main/05_Frontend_Guide.md, Docs/main/06_UIUX.md, Docs/log/log.md

5. 2026-06-12 PRD v1.2 목적 정합화 (과잉/이탈 기술 후속 분리)
Purpose: "크롤링→AI/임베딩 취합→단일 가공 기사 제공" 목적과 상관관계가 약하거나 과한 기술을 후속으로 분리해 PRD를 정렬
Changes:
- §3.0 범위 정의(Core vs Deferred) 표 신설
- 후속 강등: 주식 모듈(FR-006~008), 지식 그래프+Neo4j/AGE, Qdrant+Hybrid(BM25) 검색, BERTopic/Flair/FinBERT, Prefect/Dagster, WebSocket, OAuth, K8s, Turborepo
- FR-004 그래프DB 제거(동시출현 점수만 유지), FR-005 검색엔진→임베딩 군집·중복제거로 재정의
- §1 개요/§2 사용자 목적 중심 재서술, §5 스택표를 Core/Deferred 분리, §6 아키텍처도·§7 패키지트리·§11 MVP·§12 KPI·§13 오픈이슈 정렬
- FR-003 partition_date/content_hash 단정 표현을 DB 문서(§2.3)와 정합화
Changed files: Docs/main/02_PRD.md, Docs/log/log.md

4. 2026-06-12 DB 아키텍처 문서 신설 + 소스 범위 다국가 확장
Purpose: 크롤링→AI/임베딩→단일 가공 기사 파이프라인을 위한 최소 핵심 DB 스키마 정의 및 수집 국가 확장
Changes:
- Docs/main/03_DB_Architecture.md 신설: 효율성 우선 원칙(핵심 컬럼만, 확장 컬럼은 표 아래 언급)
- 핵심 테이블 7개 + articles.embedding(pgvector) + keyword_daily_rank 뷰 정의
- 소스 단위 category 제거(주요 채널은 전 영역 보도 → articles.category로 이관) 등 설계 판단 명시
- PRD FR-001 수집 국가 확장: US(필수) + KR + 글로벌 Top50급(BBC/Guardian/Al Jazeera/NHK 등)
- PRD FR-002 / §8 데이터모델을 03 문서 기준으로 슬림화·참조 정리
Changed files: Docs/main/03_DB_Architecture.md, Docs/main/02_PRD.md, Docs/log/log.md

3. 2026-06-11 PRD 본문 작성 (NGIP, 기술 최신화·핵심기능 정밀화·법률 부록)
Purpose: 사용자 제공 PRD 초안을 기준 문서로 작성하고 2026 기술/법률 동향 반영
Changes:
- Docs/main/02_PRD.md 스캐폴드를 전체 PRD(NGIP) 본문으로 교체
- 4대 핵심 기능(C-1 특정어 수집/C-2 키워드 랭킹/C-3 단일 쟁점 요약/C-4 동시성 수집) 별도 0장으로 정밀화
- 기술 최신화: 임베딩 MiniLM → BGE-M3/Qwen3-Embedding, MVP 저장소 pgvector + Apache AGE 단일 통합 옵션 추가
- 패키지 구조를 원 모노레포안 → Backend/Frontend/Env/Docs 체계로 재정렬
- 데이터 모델에 keyword_daily_rank 테이블, generated_articles issue_id 추가
- 부록 A 법률 리스크 검토 추가(CNN v. Perplexity 등 2026 동향, Fair Use 4요소, robots.txt/ToS, 저장·출력 정책)
Changed files: Docs/main/02_PRD.md, Docs/log/log.md

2. 2026-06-11 Env 설정 구조 및 아키텍처 룰/PRD 스캐폴드 작성
Purpose: 환경변수 트리 구조 정의, 패키지 구성 최상위 아키텍처 룰 수립, PRD 작성 준비
Changes:
- Env/config_back.json 생성: meta/db(relational·graph·cache)/global/패키지 섹션 트리 구조
- Env/config_front.json 생성: meta/api/global/패키지 섹션 트리 구조 (db 대신 api 채택)
- Docs/main/01_Architecture.md 작성: 폴더 구조, 도메인 우선 패키징·세분화 원칙, 파일 역할 접미사/분리 기준, Env 관리 규칙
- Docs/main/02_PRD.md 스캐폴드 생성 (내용 입력 대기)
Changed files: Env/config_back.json, Env/config_front.json, Docs/main/01_Architecture.md, Docs/main/02_PRD.md

1. 2026-06-11 프로젝트 기본 폴더 구조 생성
Purpose: 프로젝트 하위에 주요 패키지 및 문서 폴더 구조 초기 구성
Changes:
- 최상위 패키지 폴더 생성: Backend, Frontend, Env, Docs
- Docs 하위 폴더 생성: main, log, report
Changed files: Backend/, Frontend/, Env/, Docs/main/, Docs/log/, Docs/report/
