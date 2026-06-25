# NewsGraph 프론트엔드 가이드

- 작성일: 2026-06-12 / 버전: v1.2
- 전제 문서: `02_PRD.md`(FR-010), `04_Backend_Guide.md`(API), `06_UIUX.md`(화면 설계)
- 원칙: 최소화·효율화·유저친화. Core 페이지만 구현, 후속 페이지는 자리만 비워둠.

> v1.2 변경 요약: §5 API 연동에 응답 필드 기준(`04 §6.1`, 출처 필드 `sources`) 명시(정합성 패치 5번).
> v1.1 변경 요약: `ReferenceList`→`SourceList` 컴포넌트 rename 및 `sources` 응답 필드 반영(D-3), 랭킹 라우트를 seed 선택 기반으로 정합(C-7).

## 1. 역할 (한 줄 정의)

사용자가 **키워드를 선택하면 그 키워드의 당일 단일 쟁점 기사 + 참고한 보도(Sources) 목록**을 빠르고 읽기 쉽게 보여준다.

## 2. 기술 스택 (Core)

| 구분 | 기술 |
| --- | --- |
| 프레임워크 | Next.js (App Router) + TypeScript |
| 스타일 | TailwindCSS + shadcn/ui |
| 데이터 패칭 | Server Components(기본) + TanStack Query(클라이언트 상호작용) |
| 상태 | URL 쿼리스트링(키워드/일자) 중심 + 최소 클라이언트 상태 |
| 폼/검증 | react-hook-form + zod (관리자 CRUD) |
| 다국어 | next-intl (App Router i18n, ko/en) |
| 설정 | `Env/config_front.json`의 `api.backend.base_url`, `global.app.default_locale`/`supported_locales` |

> 후속: 의미 검색 UI, 차트(트렌드/그래프) 라이브러리, **내 공간/PDF·결제 UI(FR-013)**. 지금은 미도입.

## 3. 디렉터리 구성 (Frontend/src)

```
src/
├── app/
│   └── [locale]/              # 로케일 세그먼트(ko/en) — next-intl
│       ├── page.tsx           #   홈: 오늘의 쟁점(키워드 셀렉트 기본 진입)
│       ├── issues/[keywordId]/#   키워드별 기사 뷰 (?date= 선택)
│       │   └── page.tsx
│       ├── archive/[keywordId]/ #   일자별 쟁점 아카이브
│       ├── rankings/          #   키워드 랭킹
│       ├── admin/             #   소스·키워드 CRUD (보호)
│       └── (후속) space/      #   내 공간/PDF (FR-013, 로그인)
├── i18n/                      # next-intl 설정(로케일 감지/라우팅)
├── messages/                  # 메시지 카탈로그 ko.json / en.json (UI 문구)
├── components/
│   ├── ui/                    #   shadcn 기반 프리미티브
│   ├── KeywordSelect.tsx      #   키워드 셀렉트박스
│   ├── LocaleSwitch.tsx       #   언어 토글(ko/en)
│   ├── IssueArticle.tsx       #   단일 쟁점 본문(3요소)
│   ├── SourceList.tsx         #   참고한 보도(Sources) 목록
│   └── DatePicker.tsx
├── hooks/                     # useKeywords, useIssue 등 데이터 훅
├── lib/                       # api 클라이언트, 포맷터, 설정 로드
└── shared/                    # 공통 타입/유틸
```

- 영역/기능별 패키징(아키텍처 룰 §4). 영역 간 직접 import 금지 → `shared/` 경유.
- 모든 라우트는 `[locale]` 하위에 둔다(미들웨어가 로케일 감지·리다이렉트). 기본 로케일은 설정값.

## 4. 라우트 / 페이지 (Core)

| 라우트 | 페이지 | 핵심 동작 | 사용 API |
| --- | --- | --- | --- |
| `/` | 홈(오늘의 쟁점) | 키워드 셀렉트 → 선택 키워드 최신 쟁점 표시 | `GET /keywords`, `GET /issues?keyword_id=` |
| `/issues/[keywordId]?date=` | 키워드 기사 뷰 | 특정 키워드·일자의 단일 쟁점 + 출처 | `GET /issues?keyword_id=&date=` |
| `/archive/[keywordId]` | 쟁점 아카이브 | 일자별 쟁점 목록 → 상세 이동 | `GET /keywords/{id}/issues` |
| `/rankings` | 키워드 랭킹 | seed 선택 후 해당 맥락 일별 상위 추출 키워드 표시. seed 미선택 시 첫 번째 활성 키워드 기본 표시 | `GET /keywords/{id}/rank?date=` |
| `/admin` | 관리자 | 소스·키워드 CRUD | `/admin/*` (JWT) |

- **핵심 흐름:** `/` 진입 → `KeywordSelect`에서 키워드 선택 → URL `?keyword_id=` 갱신 → `IssueArticle` + `SourceList` 렌더.
- URL이 곧 상태: 키워드/일자를 쿼리스트링에 두어 공유·뒤로가기·SSR 캐싱에 유리.

## 5. API 연동

- 베이스 URL은 `config_front.json`의 `api.backend.base_url`에서 로드(하드코딩 금지).
- `lib/api.ts`에 fetch 래퍼(타임아웃·에러 표준화). 공개 GET은 Server Component에서 직접 호출(SSR), 상호작용/관리자(POST 등)는 TanStack Query.
- 응답 타입은 `shared/types`에 백엔드 응답 필드와 1:1로 정의(연결 일관성 — 규칙 4.2.3). **API 응답 필드는 `04_Backend_Guide.md §6.1` 기준**(출처 필드명은 `sources` — 구 `references`에서 rename됨).
- 관리자 호출은 Bearer JWT 헤더 첨부, 401 시 로그인 유도.

## 6. 핵심 컴포넌트

- `KeywordSelect`: 활성 키워드 셀렉트박스. 선택 시 라우터 쿼리 갱신.
- `LocaleSwitch`: ko/en 토글. 현재 경로 유지한 채 로케일 세그먼트 교체 + 사용자 설정 저장(쿠키).
- `IssueArticle`: 헤드라인 → 요약(3문장) → 본문 [①일어난 일 ②현재 상황 ③전망] → 태그. (문장별 `[n]` 인용 마커는 선택 — 응답에 마커가 있을 때만 표시)
- `SourceList`(참고한 보도): `GET /issues` 응답의 `sources` 객체를 받아 대표 매체 상위 N개만 `매체명. "제목". (발행일). 링크`로 표시하고, `total > shown`이면 **"외 (total-shown)개 매체"** 를 덧붙임(클릭 시 전체 펼치기 — 선택). 새 탭 + `rel="noopener nofollow"`, 매체명 강조.
- `DatePicker`: 아카이브 일자 선택(없으면 최신).

## 6.1 다국어(i18n) 구현 계획 — ko/en (FR-012)

- **라이브러리**: `next-intl`(App Router). `app/[locale]/` 라우팅 + 미들웨어로 로케일 감지(쿠키 → Accept-Language → 기본값).
- **UI 문구**: `messages/{ko,en}.json` 카탈로그(키-값). 컴포넌트는 `t('key')`로 참조하고 하드코딩 금지. 누락 키는 기본 로케일로 폴백.
- **콘텐츠(생성 리포트)**: 백엔드가 로케일별 변형을 제공 → API 호출 시 로케일 전달(`?locale=` 또는 `Accept-Language`). 응답의 headline/summary/body/tags는 해당 로케일 텍스트, 출처(매체명/링크)는 원문 유지.
- **포맷**: 날짜/숫자는 `Intl`(`next-intl` 포맷터)로 로케일 인지. 폰트는 한/영 혼용 스택(06 §6).
- **SEO**: 로케일별 `<html lang>` + `hreflang` 대체 링크, 로케일별 메타데이터.
- **전환 UX**: `LocaleSwitch`로 즉시 전환, 현재 키워드/일자 쿼리는 유지.
- **설정**: 기본·지원 로케일은 `config_front.json` `global.app.default_locale`/`supported_locales`(예: `["ko","en"]`).

## 6.2 (후속) 내 공간 · PDF · 결제 UI (FR-013)

- 페이지(로그인 보호): `space`(저장한 리포트 목록·카테고리/키워드 필터), 일자 선택 → **PDF 다운로드**(구독+패키지 보유 시 활성), 구독/결제 화면(PSP 위젯).
- **권한 표시 vs 검증**: 프론트는 버튼 활성/비활성만 담당하고, **다운로드 가능 여부·결제 금액은 백엔드가 최종 검증**(08 보안 가이드 §3·§6). 다운로드는 서명 만료 URL로 수신.
- i18n: 위 페이지·PDF 표지/섹션 라벨도 ko/en 카탈로그로 제공.

## 7. UX 품질 기준

- 로딩: 스켈레톤(기사/목록), 에러: 재시도 안내, 빈 상태: "오늘 해당 키워드 쟁점 없음" 명확 표기.
- 반응형: 모바일 우선(단일 컬럼) → 데스크톱 확장. 다크모드(시스템 연동 + 토글).
- 접근성: 셀렉트/링크 키보드 내비, 충분한 대비, 시맨틱 헤딩.
- 성능: 초기 로딩 < 2초. 기사 본문은 SSR로 즉시 표시, 목록은 페이지네이션.
- 상세 화면 설계·와이어프레임은 `06_UIUX.md` 참조.

