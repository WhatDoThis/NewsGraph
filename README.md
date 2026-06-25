# NewsGraph

특정 키워드가 포함된 뉴스를 매일 자동 수집 → 키워드 분석 → AI가 "오늘 이 키워드의 핵심 쟁점" 1편으로 정리해 제공하는 웹앱.

## 문서

- 기준 문서: [`Docs/main/`](Docs/main) — 아키텍처(01) · PRD(02) · DB(03) · 백엔드(04) · 프론트(05) · UI/UX(06) · 시스템요구사항(07) · 보안(08)
- 실행 가이드: [`Docs/report/`](Docs/report) — 단계별 제작 가이드
- 개발 로그: [`Docs/log/log.md`](Docs/log/log.md)

## 현재 단계 — 1차 프로토타입 (크롤링 + 데이터 수집)

새 채팅/에이전트는 [`Docs/report/01_Prototype_Crawl_Collect_Guide.md`](Docs/report/01_Prototype_Crawl_Collect_Guide.md) 한 문서만으로 1차 목표를 구현할 수 있다.

목표: 키워드 선택 → 크롤링 + 수집 → 수집 목록(제목/뉴스채널/URL) 확인.

## 기술 스택 (Core)

| 영역 | 기술 |
| --- | --- |
| 백엔드 | Python 3.12, FastAPI, SQLAlchemy 2.x |
| 수집 | feedparser(RSS), httpx(async), Trafilatura(후속) |
| DB | PostgreSQL 16+ |
| 프론트 | (프로토타입) 정적 HTML/JS · (본) Next.js + Tailwind + shadcn/ui |
| LLM(후속) | Claude Sonnet 4.6 / Gemini Flash(비용 모드) |

## 설정

`Env/*.example.json` 을 복사해 실제 설정 파일을 만든다. 실제 설정(시크릿 포함)은 커밋하지 않는다.

```powershell
Copy-Item Env/config_back.example.json  Env/config_back.json
Copy-Item Env/config_front.example.json Env/config_front.json
```

## 라이선스 / 원칙

- 원문 전문 재게시 금지. 다출처 팩트 재구성 + 출처 링크. RSS/API 우선, robots.txt 준수.
