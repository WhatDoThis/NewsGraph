# NewsGraph 아키텍처 룰

- 버전: v1.1
- 용어 정의는 `02_PRD.md` 상단 "용어 정의" 섹션을 따른다.

> v1.1 변경 요약: `infrastructure/`↔`storage/` 역할 경계 명확화(§3), `config/`를 `shared/config/`로 통일(§3), `workers/`·`api/routes/` 오케스트레이션 import 예외 추가(§2), 문서 인덱스 추가(§0).

본 문서는 NewsGraph 프로젝트의 폴더/패키지 구성, 코드 분리, 환경변수 관리에 대한 **최상위 규칙**이다.
코드/폴더를 추가·변경하기 전에 반드시 본 문서를 먼저 확인한다.

---

## 0. Docs/main 문서 인덱스

```
Docs/main/ 문서 인덱스
- 01_Architecture.md        : 아키텍처 룰 (코드/폴더 최상위 규칙)
- 02_PRD.md                 : 제품 요구사항 정의
- 03_DB_Architecture.md     : 데이터베이스 아키텍처
- 04_Backend_Guide.md       : 백엔드 개발 가이드
- 05_Frontend_Guide.md      : 프론트엔드 개발 가이드
- 06_UIUX.md                : UI/UX 설계
- 07_System_Requirements.md : 시스템 요구사항 (하드웨어/비용)
- 08_Security_Guide.md      : 보안 가이드
```

---

## 1. 최상위 구조

```
NewsGraph/
├── Backend/     # 서버 사이드 코드 (기능 패키지 단위)
├── Frontend/    # 클라이언트 사이드 코드 (영역/기능 패키지 단위)
├── Env/         # 민감/전역/외부연동 환경변수 (config_back.json, config_front.json)
└── Docs/        # 프로젝트 문서
    ├── main/    # 핵심 개발 문서 (아키텍처, PRD 등)
    ├── log/     # 작업 로그 (log.md)
    └── report/  # 산출물 리포트 (00_ReportIndex 로 색인 관리)
```

- 코드는 `Backend` / `Frontend` 에만 둔다. 설정값은 `Env` 에만 둔다.
- 도메인(기능) 폴더 간 직접 import 금지 → 공통 모듈은 각 측의 `shared/` 를 경유한다.

---

## 2. 패키지 구성 원칙 (Backend / Frontend 공통)

우선순위에 따라 다음 단계로 패키징한다.

1. **1단계 — 주요 기능(도메인) 패키지를 먼저 만든다.**
   - 서비스를 기능 단위로 크게 나눈 폴더를 최상위에 생성한다.
   - (예시는 참고용일 뿐 강제 아님) 크롤링, 데이터 수집/정제, 그래프 구축, API 제공 등.
2. **2단계 — 도메인 패키지 하위에 "관련 기능 묶음" 세부 패키지를 만든다.**
   - 연관된 기능끼리 하위 폴더로 묶고, 그 안에 실제 코드 파일을 둔다.
3. **3단계 — 최대한 세분화한다.**
   - 한 파일에 코드가 과도하게 몰려 가독성이 떨어지지 않도록 역할 단위로 잘게 나눈다.

> **오케스트레이션 레이어 예외:** `workers/`(Celery 태스크 정의)와 `api/routes/`(엔드포인트)는 **오케스트레이션 레이어**로서 여러 도메인 패키지의 Service를 import할 수 있는 유일한 예외이다. 단, 도메인 패키지 간 직접 import는 여전히 금지이며, 도메인 간 데이터 전달은 `shared/`에 정의된 DTO(Pydantic 스키마)를 통한다.

### 2.1 파일 역할 접미사 (role suffix)
파일은 역할로 구분하며, 파일명은 `{기능}_{역할}` 형식을 따른다.

| 역할 | 접미사 | 설명 |
| --- | --- | --- |
| 라우팅 | `router` | 엔드포인트/경로 정의 |
| 비즈니스 | `service` | 핵심 로직 |
| 데이터 접근 | `repository` / `db` | DB CRUD |
| 검증 | `schema` | 입출력 검증 (DTO 검증) |
| 타입/상수 | `types` | 타입, 상수, 공용 정의 |
| 순수 함수 | `utils` | 부수효과 없는 유틸 |
| 비동기 | `worker` / `scheduler` | 백그라운드/주기 작업 |
| 변환 | `transform` | 데이터 가공/매핑 |

### 2.2 파일 분리 기준
- 한 파일이 **150줄을 초과**하고 (그룹 3개 초과 → 그룹별 분리 / 한 그룹 함수 5개 초과 → 해당 그룹 추출) 시 분리한다.
- 분리 시 기능 키워드를 덧붙인다. (예: `crawl_service.py` → `crawl_service.py` + `crawl_service_parser.py`)
- 분리된 파일은 메인 파일에서 명시적으로 import 한다.
- 한 함수는 40줄 이내를 지향한다.
- 한 파일당 함수 그룹은 최대 3개.

### 2.3 파일 내부 구조
1. 최상단 모듈 docstring (역할별 규칙 문서 참고): `패키지경로.모듈명(한글요약)` → 설명 → `[주요 기능]` 번호+설명 → `[의존성]`.
2. docstring 다음: import(표준 → 서드파티 → shared → 동일 도메인) → 상수/설정 → 함수(주요 기능 번호 순).
3. 함수 위에는 docstring 번호 주석을 단다: `# 1.` `# 2.` ... 그룹핑 시 `# 1. [CRUD]`.

---

## 3. Backend 구조 가이드

```
Backend/
├── {domain_a}/                 # 1단계: 주요 기능 패키지
│   ├── {feature_x}/            # 2단계: 관련 기능 묶음
│   │   ├── {feature_x}_router.py
│   │   ├── {feature_x}_service.py
│   │   ├── {feature_x}_repository.py
│   │   ├── {feature_x}_schema.py
│   │   └── {feature_x}_types.py
│   └── {feature_y}/
├── {domain_b}/
├── shared/                     # 도메인 공통 모듈 (도메인 간 연결 지점)
│   └── config/                 #   Env/config_back.json 로딩 및 검증 (공통 설정 로더)
├── storage/                    # infrastructure가 만든 세션/클라이언트를 주입받아 CRUD/캐시 수행 (Repository·캐시 래퍼)
└── infrastructure/             # 외부 시스템 연결 세션/클라이언트 인스턴스 생성·관리
```

- 도메인 폴더 간 직접 import 금지. 공통 로직은 `shared/` 로 승격한다.

### 3.1 `infrastructure/` vs `storage/` 역할 경계
- **`infrastructure/`**: 외부 시스템 연결 **세션/클라이언트 인스턴스**를 생성·관리한다 — DB 세션 팩토리, Redis 연결 풀, LLM API 클라이언트 초기화, Playwright 브라우저 인스턴스 등. (검증된 인프라 코드로 격리·보호)
- **`storage/`**: `infrastructure/`가 제공하는 세션/클라이언트를 **주입받아** 실제 CRUD/캐시 로직을 수행하는 **Repository·캐시 래퍼**.
- 한 줄 요약: **`infrastructure/` = 연결을 만든다. `storage/` = 연결을 써서 데이터를 읽고 쓴다.**

### 3.2 `config/` 위치
- 설정 로딩은 **`shared/config/`** 에 둔다(최상위 `Backend/config/`를 두지 않는다).
- 사유: 설정 로딩은 모든 도메인이 사용하는 공통 기능이므로 `shared/` 하위가 자연스럽다.

---

## 4. Frontend 구조 가이드

```
Frontend/
└── (프레임워크에 따른 루트, 예: src/)
    ├── {area_a}/               # 1단계: 영역/기능 패키지
    │   ├── {feature_x}/        # 2단계: 관련 기능 묶음
    │   │   ├── components/
    │   │   ├── hooks/
    │   │   ├── services/       # API 호출
    │   │   └── types/
    │   └── {feature_y}/
    ├── shared/                 # 공통 컴포넌트/훅/유틸
    └── config/                 # Env/config_front.json 로딩
```

- 설치하는 라이브러리/프레임워크에 따라 부수 폴더·변형이 생길 수 있으나, **"영역별·기능별 패키징"** 토대는 동일하게 유지한다.
- 영역 폴더 간 직접 import 금지 → `shared/` 경유.

---

## 5. 환경변수 관리 (Env)

모든 민감/전역/외부연동 값은 `Env/config_back.json`, `Env/config_front.json` 에서 **섹션별 트리 구조**로 관리한다.
코드 내 하드코딩 금지. 각 측의 `config/` 로더를 통해서만 읽는다.

### 5.1 공통 트리 규칙
- `meta` : 서비스명/버전/실행 프로파일(`dev`/`prod` 등).
- 패키지 섹션은 **db/global 과 동일 레벨의 최상위 키**로, 패키지명을 키로 하여 패키지별로 생성한다.
- 패키지 신규 생성 시 `example_package` 블록을 복사해 패키지명으로 추가하고, `example_package` 는 제거한다.

### 5.2 config_back.json
- `db` : 데이터 저장소 연결. `relational`(postgresql) / `graph`(neo4j) / `cache`(redis) 하위 트리.
- `global` : `server`, `logging`, `security` 등 전역 설정.
- `{package}` : 각 백엔드 도메인 패키지 전용 설정.

### 5.3 config_front.json
- **`db` 대신 `api` 를 둔다.** 프런트엔드는 DB에 직접 연결하지 않고 백엔드 API/외부 서비스를 경유하므로, `db` 섹션은 의미가 없어 `api`(백엔드/외부 엔드포인트)로 대체했다.
- `global` : `app`(타이틀/로케일/테마), `feature_flags`, `external`(외부 연동 키) 등.
- `{package}` : 각 프런트 영역 패키지 전용 설정.

### 5.4 보안 권고
- 실제 시크릿 값이 채워진 config 파일은 커밋 대상에서 제외(.gitignore)하고, 빈 값의 템플릿만 버전 관리하는 것을 권장한다. (적용 시점은 사용자 결정)

---

## 6. 명명 규칙 요약
- 폴더: 도메인/기능 의미가 드러나는 소문자 스네이크/케밥 (스택 관례 우선).
- 파일: `{기능}_{역할}` (백엔드 파이썬 기준), 프런트는 프레임워크 관례 우선 + 기능/역할 구분 유지.
- 설정 키: 소문자 스네이크.
