# 01. 프로토타입 제작 가이드 — 크롤링 + 데이터 수집 + TestPage

- 작성일: 2026-06-25 / 버전: v1.0
- 목적: **1차 목표(특정 키워드 뉴스 크롤링 → DB 수집 → TestPage에서 목록 확인)** 를 새 채팅/새 에이전트가 이 문서만으로 처음부터 끝까지 구현할 수 있게 한다.
- 전제 문서: `Docs/main/01_Architecture.md`(코드 규칙), `Docs/main/03_DB_Architecture.md`(스키마 기준), `Docs/main/04_Backend_Guide.md`(백엔드 규칙). 본 문서는 그 규칙을 프로토타입 범위로 좁혀 "실행"한다.
- 용어 정의는 `Docs/main/02_PRD.md` 상단 "용어 정의"를 따른다(시드=keywords 등록어).

---

## 0. 1차 목표(범위)와 완료 기준(DoD)

### 0.1 만드는 것
- 백엔드(FastAPI)에 **키워드 목록 조회 / 수집 트리거 / 수집 기사 목록 조회** 3개 API.
- 프론트엔드 `Frontend/TestPage` — 중앙 셀렉트박스(키워드) + 오른쪽 **수집 버튼** + 하단 **수집 목록 표**(제목·뉴스채널·URL, 수집일 desc).
- DB(PostgreSQL) 최소 4개 테이블 + 시드 데이터.

### 0.2 만들지 않는 것 (1차 제외 — 후속)
- AI 요약/생성(`generated_*`), NLP 키워드 추출(`article_keywords`), 일별 랭킹(`keyword_daily_rank`).
- Celery/Redis 비동기 스케줄(프로토타입은 **API 요청 시 동기 수집**으로 단순화).
- 인증(JWT), 다국어 UI, 본문 전문 추출/중복 군집(임베딩).
- 본문(content)은 RSS 요약 수준만 저장(전문 추출은 후속).

### 0.3 완료 기준 (이 4개가 되면 1차 완료)
1. TestPage에서 셀렉트박스에 DB의 활성 키워드가 뜬다.
2. 키워드 선택 후 [수집] 클릭 → 백엔드가 활성 RSS 소스를 크롤링해 해당 키워드 매칭 기사를 `articles`+`article_seeds`에 적재한다.
3. 같은 기사를 다시 수집해도 중복 적재되지 않는다(`url` upsert).
4. 하단 목록에 제목/뉴스채널/URL이 수집일 내림차순으로 표시된다.

---

## 1. 사전 조건

| 항목 | 값 / 비고 |
| --- | --- |
| OS(개발 PC) | Windows, 터미널은 **PowerShell** 사용 |
| Python | 3.12 |
| Node.js | 18+ (프론트 정적 서버용. TestPage는 정적 HTML이라 Node 없이 브라우저로도 가능) |
| PostgreSQL | **설치 완료(원격 서버)** — host `115.68.227.200`, port `5432` |
| DB 계정 | user `news` / DB `news_data` (본 문서 §3에서 명령어로 생성/확인) |
| 접속 제어 | `pg_hba.conf` 에 클라이언트 허용 규칙 추가(§3.2) |

> 규칙: 터미널에서 `2>&1` 미사용. 디버깅은 실시간 로그 출력. 시크릿이 든 `config_back.json`은 커밋 금지(이미 `.gitignore` 처리됨).

---

## 2. 폴더 / 패키지 구조 (프로토타입 한정)

`Docs/main/04_Backend_Guide.md §3`의 도메인 구조를 따르되, 1차에 필요한 패키지만 만든다.

```
NewsGraph/
├── Backend/
│   ├── shared/
│   │   └── config/            # config_back.json 로더 (config_loader.py)
│   ├── infrastructure/
│   │   └── db_session.py      # SQLAlchemy 엔진/세션 팩토리 생성
│   ├── storage/
│   │   └── rdb/
│   │       ├── models.py      # ORM 모델 (news_sources/keywords/articles/article_seeds)
│   │       └── article_repository.py  # upsert/조회 (ON CONFLICT)
│   ├── crawler/
│   │   ├── feeds/
│   │   │   └── rss_collector.py        # RSS fetch + 파싱
│   │   └── filters/
│   │       └── keyword_matcher.py      # 키워드 매칭(언어 동일) + 카테고리 규칙
│   ├── api/
│   │   └── routes/
│   │       ├── keywords_router.py      # GET /keywords
│   │       └── collect_router.py       # POST /collect, GET /articles
│   ├── main.py                # FastAPI 앱 엔트리 (라우터 등록)
│   └── pyproject.toml         # 의존성
└── Frontend/
    └── TestPage/
        ├── index.html         # 셀렉트 + 수집 버튼 + 목록 표
        └── app.js             # API 호출 (fetch)
```

- 파일명 규칙: `{기능}_{역할}.py`. 150줄 초과 시 분리(`04 §3`).
- 도메인 간 직접 import 금지. `api/routes/`는 오케스트레이션 레이어라 여러 도메인 Service import 허용(`01 §2`).
- 모든 `.py` 최상단에 한글 모듈 docstring 헤더 작성(아래 §4.0 템플릿).

---

## 3. DB 구축 — 전부 명령어 (mig/sql 파일 없음)

> 원칙: 마이그레이션/`.sql` 파일을 만들지 않는다. 아래 명령을 그대로 실행한다.
> 서버 측(§3.1·3.2)은 PostgreSQL 호스트(115.68.227.200)에서 실행. 테이블 생성(§3.3~3.5)은 로컬 PowerShell에서 원격 접속으로 실행 가능.

### 3.1 유저 / DB 생성 (PostgreSQL 호스트에서, postgres 슈퍼유저로)

```bash
# 1) 계정 생성 (비밀번호는 실제 값으로 교체)
sudo -u postgres psql -c "CREATE USER news WITH PASSWORD 'CHANGE_ME_STRONG';"

# 2) DB 생성 (소유자 news)
sudo -u postgres psql -c "CREATE DATABASE news_data OWNER news ENCODING 'UTF8';"

# 3) 권한 부여
sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE news_data TO news;"

# 4) 생성 확인
sudo -u postgres psql -c "\du news"
sudo -u postgres psql -c "\l news_data"
```

### 3.2 원격 접속 허용 (postgresql.conf + pg_hba.conf)

```bash
# 설정 파일 경로 확인
sudo -u postgres psql -c "SHOW config_file;"        # postgresql.conf
sudo -u postgres psql -c "SHOW hba_file;"           # pg_hba.conf

# (a) postgresql.conf: 외부 인터페이스 listen 허용
#     listen_addresses = '*'  로 설정 (주석 해제 후 변경)
sudo sed -i "s/^#\?listen_addresses.*/listen_addresses = '*'/" $(sudo -u postgres psql -tAc "SHOW config_file;")

# (b) pg_hba.conf: 접속 클라이언트 IP 허용 (개발: 특정 IP/32 권장, 광범위 허용은 지양)
#     아래 한 줄을 pg_hba.conf 끝에 추가 (scram-sha-256 인증)
echo "host    news_data    news    <개발PC_공인IP>/32    scram-sha-256" | sudo tee -a $(sudo -u postgres psql -tAc "SHOW hba_file;")

# (c) 재시작 적용
sudo systemctl restart postgresql
```

> 보안: `0.0.0.0/0` 전체 허용은 개발 단계라도 피하고, 본인 공인 IP `/32`만 허용한다.

### 3.3 테이블 생성 (로컬 PowerShell에서 원격 접속 — psql 필요)

psql이 로컬에 없으면 PostgreSQL 클라이언트만 설치하거나, DB 호스트에서 `psql news_data news` 로 접속해 동일 SQL을 실행한다. 비밀번호는 환경변수로 전달.

```powershell
# PowerShell: 비밀번호 환경변수 + 접속 문자열
$env:PGPASSWORD = "CHANGE_ME_STRONG"
$CONN = "host=115.68.227.200 port=5432 dbname=news_data user=news"

# 4개 테이블을 한 번에 생성 (here-string 으로 psql 표준입력에 전달 — 파일 미사용)
@"
CREATE TABLE IF NOT EXISTS news_sources (
  id                 BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name               VARCHAR(200) NOT NULL,
  url                TEXT         NOT NULL,
  channel_type       VARCHAR(20)  NOT NULL DEFAULT 'rss',
  country            VARCHAR(20),
  language           VARCHAR(10),
  is_active          BOOLEAN      NOT NULL DEFAULT TRUE,
  crawl_interval_min INT          NOT NULL DEFAULT 15,
  last_crawled_at    TIMESTAMPTZ,
  tier               SMALLINT     NOT NULL DEFAULT 2
);

CREATE TABLE IF NOT EXISTS keywords (
  id        BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  term      VARCHAR(200) NOT NULL UNIQUE,
  language  VARCHAR(10)  NOT NULL,
  domain    VARCHAR(30),
  is_active BOOLEAN      NOT NULL DEFAULT TRUE
);

CREATE TABLE IF NOT EXISTS articles (
  id             BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  source_id      BIGINT NOT NULL REFERENCES news_sources(id),
  url            TEXT   NOT NULL UNIQUE,
  url_normalized TEXT,
  title          TEXT   NOT NULL,
  content        TEXT,
  language       VARCHAR(10),
  category       VARCHAR(20),
  published_at   TIMESTAMPTZ,
  crawled_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE IF NOT EXISTS article_seeds (
  article_id BIGINT NOT NULL REFERENCES articles(id)  ON DELETE CASCADE,
  keyword_id BIGINT NOT NULL REFERENCES keywords(id)  ON DELETE CASCADE,
  PRIMARY KEY (article_id, keyword_id)
);

-- 인덱스 (03 §5 최소 인덱스)
CREATE UNIQUE INDEX IF NOT EXISTS ux_articles_url_norm
  ON articles(url_normalized) WHERE url_normalized IS NOT NULL;
CREATE INDEX IF NOT EXISTS ix_articles_crawled_at ON articles(crawled_at DESC);
CREATE INDEX IF NOT EXISTS ix_sources_active ON news_sources(is_active, last_crawled_at);
"@ | psql $CONN
```

### 3.4 시드 데이터 (소스 + 키워드) — INSERT 명령

```powershell
@"
-- 뉴스 소스(RSS) 예시. URL은 변경될 수 있으니 동작 확인 후 사용.
INSERT INTO news_sources (name, url, channel_type, country, language, tier, crawl_interval_min) VALUES
  ('BBC News',     'http://feeds.bbci.co.uk/news/rss.xml',        'rss', 'GLOBAL', 'en', 1, 15),
  ('The Guardian', 'https://www.theguardian.com/world/rss',       'rss', 'GLOBAL', 'en', 1, 15),
  ('연합뉴스',      'https://www.yna.co.kr/rss/news.xml',          'rss', 'KR',     'ko', 1, 15),
  ('한겨레',        'http://www.hani.co.kr/rss/',                  'rss', 'KR',     'ko', 2, 15)
ON CONFLICT DO NOTHING;

-- 시드 키워드 (셀렉트박스 노출 대상)
INSERT INTO keywords (term, language, domain, is_active) VALUES
  ('Tesla',     'en', 'tech',     TRUE),
  ('inflation', 'en', 'economy',  TRUE),
  ('삼성전자',   'ko', 'tech',     TRUE),
  ('대통령',     'ko', 'politics', TRUE)
ON CONFLICT (term) DO NOTHING;
"@ | psql $CONN
```

### 3.5 접속/적재 확인

```powershell
psql $CONN -c "SELECT id, name, language, tier FROM news_sources ORDER BY id;"
psql $CONN -c "SELECT id, term, language, is_active FROM keywords ORDER BY id;"
psql $CONN -c "SELECT count(*) AS article_cnt FROM articles;"
```

---

## 4. 백엔드 구현 가이드 (FastAPI, 동기 수집)

### 4.0 공통 — 파일 헤더 규칙 (필수)

모든 `.py` 최상단에 한글 docstring 헤더를 넣는다(`Docs/main` 규칙 6/5). 예:

```python
"""
rss_collector (RSS 수집기)
==========================
활성 news_sources(channel_type='rss')에서 피드를 받아 엔트리(제목/링크/요약/발행일)를 파싱한다.

[주요 기능]
- fetch_feed: httpx로 피드 원문 비동기 수신
- parse_entries: feedparser로 엔트리 정규화

[Functions]
- async fetch_feed(url) -> bytes
- parse_entries(raw, source) -> list[RawArticle]

[Dependencies]
- httpx, feedparser
- shared.config (타임아웃/UA)
"""
```

### 4.1 의존성 (`Backend/pyproject.toml`)

```toml
[project]
name = "newsgraph-backend"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
  "fastapi>=0.115",
  "uvicorn[standard]>=0.30",
  "sqlalchemy>=2.0",
  "psycopg[binary]>=3.2",   # PostgreSQL 드라이버
  "httpx>=0.27",
  "feedparser>=6.0",
  "pydantic>=2.8",
]
```

설치(권장: uv):

```powershell
cd Backend
# uv 사용 시
uv venv; .\.venv\Scripts\Activate.ps1; uv pip install -e .
# 또는 pip
python -m venv .venv; .\.venv\Scripts\Activate.ps1; pip install -e .
```

### 4.2 설정 로더 — `shared/config/config_loader.py`

`Env/config_back.json`을 읽어 dict로 제공(하드코딩 금지, `04 §7`). 파일이 없으면 즉시 에러(가드절).

```python
import json
from functools import lru_cache
from pathlib import Path

_CONFIG_PATH = Path(__file__).resolve().parents[3] / "Env" / "config_back.json"

@lru_cache
def get_config() -> dict:
    if not _CONFIG_PATH.exists():
        raise FileNotFoundError(f"[get_config] 설정 파일 없음: {_CONFIG_PATH} (config_back.example.json 복사)")
    with _CONFIG_PATH.open(encoding="utf-8") as f:
        return json.load(f)
```

### 4.3 DB 세션 — `infrastructure/db_session.py`

`db.relational` 설정으로 SQLAlchemy 엔진/세션 팩토리 생성. 세션은 컨텍스트 매니저로(`04 §8`).

```python
from contextlib import contextmanager
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, Session
from shared.config.config_loader import get_config

def _build_url() -> str:
    db = get_config()["db"]["relational"]
    return (f"postgresql+psycopg://{db['user']}:{db['password']}"
            f"@{db['host']}:{db['port']}/{db['database']}")

# 워커 동시성 ↔ 풀 크기 정합(04 §5.1). 프로토타입은 소형 풀로 충분.
_engine = create_engine(_build_url(), pool_size=8, max_overflow=4, pool_pre_ping=True, future=True)
SessionLocal = sessionmaker(bind=_engine, class_=Session, expire_on_commit=False, future=True)

@contextmanager
def db_session():
    s = SessionLocal()
    try:
        yield s
        s.commit()
    except Exception:
        s.rollback()
        raise
    finally:
        s.close()
```

### 4.4 모델 — `storage/rdb/models.py`

§3.3 테이블과 1:1. (4개만)

```python
from datetime import datetime
from sqlalchemy import BigInteger, Boolean, ForeignKey, Integer, SmallInteger, String, Text, TIMESTAMP, func
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

class Base(DeclarativeBase): ...

class NewsSource(Base):
    __tablename__ = "news_sources"
    id: Mapped[int] = mapped_column(BigInteger, primary_key=True)
    name: Mapped[str] = mapped_column(String(200))
    url: Mapped[str] = mapped_column(Text)
    channel_type: Mapped[str] = mapped_column(String(20), default="rss")
    country: Mapped[str | None] = mapped_column(String(20))
    language: Mapped[str | None] = mapped_column(String(10))
    is_active: Mapped[bool] = mapped_column(Boolean, default=True)
    crawl_interval_min: Mapped[int] = mapped_column(Integer, default=15)
    last_crawled_at: Mapped[datetime | None] = mapped_column(TIMESTAMP(timezone=True))
    tier: Mapped[int] = mapped_column(SmallInteger, default=2)

class Keyword(Base):
    __tablename__ = "keywords"
    id: Mapped[int] = mapped_column(BigInteger, primary_key=True)
    term: Mapped[str] = mapped_column(String(200), unique=True)
    language: Mapped[str] = mapped_column(String(10))
    domain: Mapped[str | None] = mapped_column(String(30))
    is_active: Mapped[bool] = mapped_column(Boolean, default=True)

class Article(Base):
    __tablename__ = "articles"
    id: Mapped[int] = mapped_column(BigInteger, primary_key=True)
    source_id: Mapped[int] = mapped_column(BigInteger, ForeignKey("news_sources.id"))
    url: Mapped[str] = mapped_column(Text, unique=True)
    url_normalized: Mapped[str | None] = mapped_column(Text)
    title: Mapped[str] = mapped_column(Text)
    content: Mapped[str | None] = mapped_column(Text)
    language: Mapped[str | None] = mapped_column(String(10))
    category: Mapped[str | None] = mapped_column(String(20))
    published_at: Mapped[datetime | None] = mapped_column(TIMESTAMP(timezone=True))
    crawled_at: Mapped[datetime] = mapped_column(TIMESTAMP(timezone=True), server_default=func.now())

class ArticleSeed(Base):
    __tablename__ = "article_seeds"
    article_id: Mapped[int] = mapped_column(BigInteger, ForeignKey("articles.id", ondelete="CASCADE"), primary_key=True)
    keyword_id: Mapped[int] = mapped_column(BigInteger, ForeignKey("keywords.id", ondelete="CASCADE"), primary_key=True)
```

### 4.5 리포지토리 — `storage/rdb/article_repository.py` (멱등 upsert)

`04 §5.1` 규칙: check-then-insert 금지, `INSERT ... ON CONFLICT`. PostgreSQL용 `insert().on_conflict_do_nothing()` 사용.

```python
from sqlalchemy import select
from sqlalchemy.dialects.postgresql import insert
from storage.rdb.models import Article, ArticleSeed, NewsSource, Keyword

def list_active_keywords(s):
    return s.execute(select(Keyword).where(Keyword.is_active.is_(True)).order_by(Keyword.id)).scalars().all()

def list_active_sources(s):
    return s.execute(select(NewsSource).where(NewsSource.is_active.is_(True))).scalars().all()

def upsert_article(s, *, source_id, url, url_normalized, title, content, language, category, published_at) -> int | None:
    """url UNIQUE 충돌 시 무시. 신규면 id 반환, 기존이면 url로 재조회해 id 반환."""
    stmt = (insert(Article)
            .values(source_id=source_id, url=url, url_normalized=url_normalized, title=title,
                    content=content, language=language, category=category, published_at=published_at)
            .on_conflict_do_nothing(index_elements=["url"])
            .returning(Article.id))
    row = s.execute(stmt).first()
    if row:
        return row[0]
    return s.execute(select(Article.id).where(Article.url == url)).scalar_one_or_none()

def link_seed(s, article_id: int, keyword_id: int) -> None:
    s.execute(insert(ArticleSeed).values(article_id=article_id, keyword_id=keyword_id)
              .on_conflict_do_nothing(index_elements=["article_id", "keyword_id"]))

def list_articles_by_keyword(s, keyword_id: int, limit: int = 100):
    stmt = (select(Article.id, Article.title, NewsSource.name, Article.url, Article.crawled_at)
            .join(ArticleSeed, ArticleSeed.article_id == Article.id)
            .join(NewsSource, NewsSource.id == Article.source_id)
            .where(ArticleSeed.keyword_id == keyword_id)
            .order_by(Article.crawled_at.desc()).limit(limit))
    return s.execute(stmt).all()
```

### 4.6 RSS 수집 — `crawler/feeds/rss_collector.py`

httpx로 피드를 받고 feedparser로 파싱. fetch/parse는 **DB 트랜잭션 밖**에서 수행(`04 §5.1`).

```python
from dataclasses import dataclass
from datetime import datetime, timezone
import time
import feedparser, httpx
from shared.config.config_loader import get_config

@dataclass
class RawArticle:
    title: str
    url: str
    summary: str
    published_at: datetime | None

async def fetch_feed(url: str) -> bytes:
    opt = get_config()["crawler"]["options"]
    timeout = opt["request_timeout_ms"] / 1000
    headers = {"User-Agent": opt["user_agent"]}
    async with httpx.AsyncClient(timeout=timeout, headers=headers, follow_redirects=True) as client:
        resp = await client.get(url)
        resp.raise_for_status()
        return resp.content

def parse_entries(raw: bytes) -> list[RawArticle]:
    feed = feedparser.parse(raw)
    out: list[RawArticle] = []
    for e in feed.entries:
        link = getattr(e, "link", None)
        title = getattr(e, "title", None)
        if not link or not title:
            continue
        published = None
        if getattr(e, "published_parsed", None):
            published = datetime.fromtimestamp(time.mktime(e.published_parsed), tz=timezone.utc)
        out.append(RawArticle(title=title.strip(), url=link.strip(),
                              summary=getattr(e, "summary", "") or "", published_at=published))
    return out
```

### 4.7 키워드 매칭 + URL 정규화 — `crawler/filters/keyword_matcher.py`

매칭은 **키워드 언어 == 소스 언어** 조건 AND(`C-1`). URL 정규화는 추적 파라미터 제거 수준(프로토타입).

```python
from urllib.parse import urlsplit, urlunsplit, parse_qsl, urlencode

_TRACKING = {"utm_source", "utm_medium", "utm_campaign", "utm_term", "utm_content", "fbclid", "gclid"}

def normalize_url(url: str) -> str:
    parts = urlsplit(url.strip())
    scheme = "https"
    netloc = parts.netloc.lower().removeprefix("www.").removeprefix("m.")
    query = urlencode([(k, v) for k, v in parse_qsl(parts.query) if k.lower() not in _TRACKING])
    path = parts.path.rstrip("/")
    return urlunsplit((scheme, netloc, path, query, ""))

def matches(keyword_term: str, keyword_lang: str, source_lang: str | None, title: str, summary: str) -> bool:
    if source_lang and keyword_lang and source_lang != keyword_lang:
        return False  # 언어 동일 매칭(C-1)
    haystack = f"{title} {summary}".lower()
    return keyword_term.lower() in haystack
```

### 4.8 라우터

`api/routes/keywords_router.py`:

```python
from fastapi import APIRouter
from infrastructure.db_session import db_session
from storage.rdb import article_repository as repo

router = APIRouter(prefix="/api/v1", tags=["keywords"])

@router.get("/keywords")
def get_keywords():
    with db_session() as s:
        rows = repo.list_active_keywords(s)
        return [{"id": k.id, "term": k.term, "language": k.language, "domain": k.domain} for k in rows]
```

`api/routes/collect_router.py` (동기 수집 트리거 + 목록 조회):

```python
from fastapi import APIRouter, HTTPException
from pydantic import BaseModel
from infrastructure.db_session import db_session
from storage.rdb import article_repository as repo
from storage.rdb.models import Keyword
from crawler.feeds.rss_collector import fetch_feed, parse_entries
from crawler.filters.keyword_matcher import matches, normalize_url

router = APIRouter(prefix="/api/v1", tags=["collect"])

class CollectRequest(BaseModel):
    keyword_id: int

@router.post("/collect")
async def collect(req: CollectRequest):
    # 1) 키워드/소스 로드 (짧은 읽기)
    with db_session() as s:
        kw = s.get(Keyword, req.keyword_id)
        if not kw:
            raise HTTPException(404, "keyword not found")
        kw_term, kw_lang = kw.term, kw.language
        sources = [(x.id, x.url, x.language) for x in repo.list_active_sources(s)]

    collected = 0
    # 2) fetch/parse 는 트랜잭션 밖 (04 §5.1)
    for source_id, url, src_lang in sources:
        try:
            raw = await fetch_feed(url)
            entries = parse_entries(raw)
        except Exception as e:
            print(f"[collect] source fetch 실패 source_id={source_id} url={url} err={e}")
            continue
        # 3) 매칭 후 짧은 쓰기 트랜잭션
        with db_session() as s:
            for art in entries:
                if not matches(kw_term, kw_lang, src_lang, art.title, art.summary):
                    continue
                aid = repo.upsert_article(s, source_id=source_id, url=art.url,
                    url_normalized=normalize_url(art.url), title=art.title,
                    content=art.summary, language=src_lang, category="general",
                    published_at=art.published_at)
                if aid:
                    repo.link_seed(s, aid, req.keyword_id)
                    collected += 1
    return {"keyword_id": req.keyword_id, "matched_links": collected}

@router.get("/articles")
def get_articles(keyword_id: int, limit: int = 100):
    with db_session() as s:
        rows = repo.list_articles_by_keyword(s, keyword_id, limit)
        return [{"id": r[0], "title": r[1], "source_name": r[2], "url": r[3],
                 "crawled_at": r[4].isoformat()} for r in rows]
```

### 4.9 앱 엔트리 — `Backend/main.py`

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from api.routes import keywords_router, collect_router

app = FastAPI(title="NewsGraph Prototype API")
app.add_middleware(CORSMiddleware, allow_origins=["*"], allow_methods=["*"], allow_headers=["*"])
app.include_router(keywords_router.router)
app.include_router(collect_router.router)

@app.get("/health")
def health():
    return {"status": "ok"}
```

### 4.10 실행

```powershell
cd Backend
.\.venv\Scripts\Activate.ps1
uvicorn main:app --reload --host 0.0.0.0 --port 8000
# 확인
#   GET  http://localhost:8000/health
#   GET  http://localhost:8000/api/v1/keywords
```

> CORS는 프로토타입 편의로 전체 허용(`*`). 운영 전 도메인 화이트리스트로 제한할 것.

---

## 5. 프론트엔드 — `Frontend/TestPage`

프로토타입은 **빌드 없는 단일 정적 페이지**(HTML + vanilla JS fetch)로 구성한다. 본 화면 구성과 무관하게 폐기 가능하며, 오직 백엔드 API만 소비한다(추후 본 UI는 동일 API로 새로 제작).

### 5.1 `Frontend/TestPage/index.html`

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <title>NewsGraph TestPage</title>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 900px; margin: 40px auto; padding: 0 16px; }
    .bar { display: flex; gap: 12px; align-items: center; justify-content: center; margin: 24px 0; }
    select, button { padding: 8px 12px; font-size: 14px; }
    button { cursor: pointer; }
    table { width: 100%; border-collapse: collapse; margin-top: 16px; }
    th, td { border-bottom: 1px solid #e5e5e5; padding: 8px; text-align: left; font-size: 14px; }
    th { background: #fafafa; }
    a { color: #2563eb; text-decoration: none; }
    #status { text-align: center; color: #888; min-height: 20px; }
  </style>
</head>
<body>
  <h2 style="text-align:center">NewsGraph 수집 테스트</h2>
  <div class="bar">
    <select id="keyword"></select>
    <button id="collectBtn">수집</button>
  </div>
  <div id="status"></div>
  <table>
    <thead><tr><th>제목</th><th>뉴스채널</th><th>URL</th></tr></thead>
    <tbody id="rows"></tbody>
  </table>
  <script src="./app.js"></script>
</body>
</html>
```

### 5.2 `Frontend/TestPage/app.js`

```javascript
// 백엔드 베이스 URL — config_front.json 의 api.backend.base_url 과 일치시킬 것
const API = "http://localhost:8000/api/v1";

const $keyword = document.getElementById("keyword");
const $rows = document.getElementById("rows");
const $status = document.getElementById("status");
const $btn = document.getElementById("collectBtn");

async function loadKeywords() {
  const res = await fetch(`${API}/keywords`);
  const list = await res.json();
  $keyword.innerHTML = list
    .map((k) => `<option value="${k.id}">${k.term} (${k.language})</option>`)
    .join("");
}

async function loadArticles(keywordId) {
  const res = await fetch(`${API}/articles?keyword_id=${keywordId}&limit=100`);
  const list = await res.json();
  $rows.innerHTML = list
    .map((a) => `<tr><td>${a.title}</td><td>${a.source_name}</td>` +
                `<td><a href="${a.url}" target="_blank" rel="noopener">열기</a></td></tr>`)
    .join("");
  $status.textContent = `총 ${list.length}건 (수집일 내림차순)`;
}

$btn.addEventListener("click", async () => {
  const id = $keyword.value;
  if (!id) return;
  $btn.disabled = true;
  $status.textContent = "수집 중...";
  try {
    const res = await fetch(`${API}/collect`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ keyword_id: Number(id) }),
    });
    const r = await res.json();
    $status.textContent = `수집 완료 (매칭 링크 ${r.matched_links}건)`;
    await loadArticles(id);
  } catch (e) {
    $status.textContent = `오류: ${e}`;
  } finally {
    $btn.disabled = false;
  }
});

$keyword.addEventListener("change", () => loadArticles($keyword.value));
loadKeywords().then(() => { if ($keyword.value) loadArticles($keyword.value); });
```

### 5.3 실행

```powershell
cd Frontend/TestPage
# 가장 단순: 브라우저로 index.html 직접 열기 (file://) — CORS 전체 허용이라 동작
# 또는 정적 서버
python -m http.server 5500
#   http://localhost:5500/ 접속
```

---

## 6. config 연동

1. `Env/config_back.example.json` → 복사 → `Env/config_back.json` 생성 후 `db.relational.password` 채움.
2. `Env/config_front.example.json` → 복사 → `Env/config_front.json` (TestPage는 `app.js`의 `API` 상수를 직접 사용하므로 1차에는 참고용).
3. 두 실제 파일은 `.gitignore`로 커밋되지 않는다.

---

## 7. End-to-End 검증 시나리오

| # | 행동 | 기대 결과 |
| --- | --- | --- |
| 1 | `GET /health` | `{"status":"ok"}` |
| 2 | `GET /api/v1/keywords` | 시드 키워드 4건 JSON |
| 3 | TestPage 접속 | 셀렉트박스에 키워드 노출 |
| 4 | 'Tesla' 선택 → [수집] | `matched_links > 0`, 하단 표에 영문 기사 노출 |
| 5 | 같은 키워드 재수집 | 기사 수가 폭증하지 않음(url upsert 동작) |
| 6 | '삼성전자' 선택 → [수집] | ko 소스(연합/한겨레) 기준 매칭 |
| 7 | DB 확인 `SELECT count(*) FROM articles;` | 표시 건수와 정합 |

> 매칭 0건이면: ① 해당 RSS에 키워드가 실제로 없음(정상), ② 소스 language ≠ 키워드 language(C-1로 필터됨), ③ RSS URL 변경(소스 url 교체)을 점검.

---

## 8. 에이전트별 작업 분할 (섹션 단위 병렬 제작 가이드)

새 채팅에서 본 문서를 컨텍스트로 두고 아래 단위로 나눠 진행하면 충돌이 적다. 의존 순서대로.

| 순서 | 에이전트 작업 | 산출물 | 의존 |
| --- | --- | --- | --- |
| 1 | DB 구축 | §3 명령 실행 → 테이블·시드 | 없음 |
| 2 | 백엔드 코어 | `shared/config`, `infrastructure/db_session`, `storage/rdb/models` | 1 |
| 3 | 수집 도메인 | `crawler/feeds`, `crawler/filters`, `storage/rdb/article_repository` | 2 |
| 4 | API | `api/routes/*`, `main.py` | 3 |
| 5 | 프론트 | `Frontend/TestPage/*` | 4 |
| 6 | E2E 검증 | §7 시나리오 통과 | 5 |

각 작업은 "해당 파일만 생성/수정"으로 한정하고, 다른 도메인 파일은 건드리지 않는다(`Docs/main` 코드 수정 규칙 3).

---

## 9. 1차 완료 체크리스트 (DoD)

- [ ] §3 테이블 4개 + 시드 생성 완료, 원격 접속 확인
- [ ] `Env/config_back.json` 작성(비밀번호 포함, 미커밋)
- [ ] `GET /api/v1/keywords` 정상
- [ ] `POST /api/v1/collect` 로 기사 적재 + `article_seeds` 연결
- [ ] url 재수집 시 중복 미적재 확인
- [ ] `GET /api/v1/articles?keyword_id=` 수집일 desc 정렬
- [ ] TestPage에서 셀렉트→수집→목록 표시 전 과정 동작

---

## 10. 다음 단계 (2차 이후, 본 문서 범위 밖)

- 본문 전문 추출(Trafilatura) + 휴리스틱 중복제거(제목 Jaccard, `dedup/` 도메인).
- Celery + Redis 비동기 스케줄(`crawl_sources`)로 수집 자동화(`04 §9`).
- NLP 키워드 추출·랭킹(`article_keywords`, `keyword_daily_rank`).
- AI 단일 쟁점 생성(`generated_articles` + i18n) — `07 §6.2` LLM 정책.
- 관리자 인증(JWT) + 소스/키워드 CRUD UI.

> 본 문서는 1차 프로토타입 전용 실행 가이드다. 스키마/아키텍처 변경이 필요하면 먼저 `Docs/main/` 기준 문서를 갱신한 뒤 본 문서를 따라간다.





