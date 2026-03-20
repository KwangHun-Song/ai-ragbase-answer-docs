# Phase 0~1 코드 리뷰

## 리뷰 정보

- **리뷰 일시**: 2026-02-27
- **리뷰 대상 커밋**: `754a070` (Phase 0~1: 환경 설정 및 프로젝트 부트스트랩)
- **리뷰 범위**: T0(환경 설정), T1(Docker Compose), T2(Backend 스캐폴드), T3(Frontend 스캐폴드)

---

## 리뷰 결과 요약

| 심각도 | 건수 | 핵심 |
|--------|------|------|
| **Critical** | 2 | Neo4j 인증 미설정, ChromaDB 포트 불일치 |
| **High** | 2 | 패키지 버전 미고정, CORS 하드코딩 |
| **Medium** | 3 | docker-compose version 경고, .dockerignore 누락, DB 포트 노출 |
| **Low** | 3 | 보일러플레이트 잔존, 다크모드 CSS, 기본 README |

---

## Critical

### C-1. Neo4j 인증 설정 누락

- **파일**: `docker-compose.yml:82-98`, `.env.example`
- **내용**: Neo4j 5 Docker 이미지는 `NEO4J_AUTH` 환경 변수를 사용한다. `.env.example`에는 `NEO4J_USER`와 `NEO4J_PASSWORD`만 정의되어 있고, Neo4j 컨테이너가 인식하는 `NEO4J_AUTH`가 없다. 컨테이너 기동 시 인증이 올바르게 설정되지 않는다.
- **영향**: Phase 2의 T6(Neo4j 설정)에서 연결 실패 발생
- **수정 방안**:

```yaml
# docker-compose.yml - neo4j 서비스에 environment 추가
neo4j:
  image: neo4j:5-community
  environment:
    - NEO4J_AUTH=${NEO4J_USER:-neo4j}/${NEO4J_PASSWORD:-neo4j-password}
```

```bash
# .env.example에 추가
NEO4J_AUTH=neo4j/neo4j-password
```

### C-2. ChromaDB 포트 불일치

- **파일**: `backend/app/core/config.py:33`, `docker-compose.yml:52`, `.env.example:25`
- **내용**: 세 곳의 포트 값이 모두 다르다.

| 위치 | 값 | 설명 |
|------|-----|------|
| `config.py` 기본값 | `CHROMA_PORT: int = 8001` | 어디와도 불일치 |
| `.env.example` | `CHROMA_PORT=8000` | Docker 내부 포트와 일치 |
| `docker-compose.yml` | `8100:8000` (호스트:컨테이너) | 내부 8000, 외부 8100 |

- **영향**: Backend 컨테이너가 Docker 내부 네트워크로 ChromaDB에 접근할 때 포트 8001로 연결을 시도하여 T5(ChromaDB 설정)에서 연결 실패 발생
- **수정 방안**: `config.py`에서 `CHROMA_PORT: int = 8000`으로 변경

---

## High

### H-1. requirements.txt 버전 미고정

- **파일**: `backend/requirements.txt`
- **내용**: 모든 18개 패키지가 버전 없이 나열되어 있다. 빌드 시점에 따라 다른 버전이 설치되어 재현성을 보장할 수 없다. `langchain`, `langgraph` 등 빠르게 변하는 라이브러리는 breaking change 위험이 높다.
- **수정 방안**: 최소한 major.minor 수준으로 버전을 고정한다.

```txt
fastapi>=0.115,<1.0
uvicorn[standard]>=0.34,<1.0
pydantic-settings>=2.7,<3.0
httpx>=0.28,<1.0
sqlalchemy[asyncio]>=2.0,<3.0
asyncpg>=0.30,<1.0
alembic>=1.14,<2.0
chromadb>=0.6,<1.0
neo4j>=5.27,<6.0
apscheduler>=3.10,<4.0
openai>=1.65,<2.0
langchain>=0.3,<0.4
langchain-openai>=0.3,<0.4
langgraph>=0.4,<0.5
beautifulsoup4>=4.12,<5.0
tiktoken>=0.8,<1.0
sse-starlette>=2.2,<3.0
structlog>=24.0,<26.0
```

### H-2. CORS origins 하드코딩

- **파일**: `backend/app/main.py:21`
- **내용**: `allow_origins=["http://localhost:3000"]`으로 하드코딩되어 있다. Docker Compose 환경이나 프로덕션에서는 도메인이 달라질 수 있다.
- **수정 방안**: 환경 변수에서 읽도록 변경한다.

```python
# config.py에 추가
CORS_ORIGINS: str = "http://localhost:3000"  # comma-separated

# main.py에서
from app.core.config import get_settings

settings = get_settings()
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.CORS_ORIGINS.split(","),
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

---

## Medium

### M-1. Docker Compose version 필드 불필요

- **파일**: `docker-compose.yml:1`
- **내용**: `version: "3.9"`는 Docker Compose V2(현재 기본)에서 무시되며 경고를 출력한다.
- **수정 방안**: `version: "3.9"` 행을 제거한다.

### M-2. .dockerignore 파일 누락

- **파일**: `backend/`, `frontend/`
- **내용**: 두 프로젝트 모두 `.dockerignore`가 없다. `COPY . .` 시 불필요한 파일(`__pycache__`, `node_modules`, `.env`, `.git` 등)이 이미지에 포함되어 이미지 크기 증가 및 보안 위험(`.env` 포함)이 발생한다.
- **수정 방안**:

Backend `backend/.dockerignore`:

```
__pycache__/
*.pyc
.venv/
.env
.git/
```

Frontend `frontend/.dockerignore`:

```
node_modules/
.next/
.env*
.git/
```

### M-3. 데이터 서비스 포트 외부 노출

- **파일**: `docker-compose.yml:67, 85-86, 52`
- **내용**: PostgreSQL(5432), Neo4j(7474, 7687), ChromaDB(8100) 모두 호스트에 포트가 노출되어 있다. 설계 문서에서 "사내 전용 인트라넷"이라 명시한 만큼, 프로덕션에서는 데이터 서비스 포트를 내부 네트워크로만 제한해야 한다.
- **수정 방안**: 개발용 의도라면 주석으로 표시하고, 프로덕션용 docker-compose 오버라이드를 별도로 준비한다.

---

## Low

### L-1. Frontend 보일러플레이트 파일 잔존

- **파일**: `frontend/public/file.svg`, `globe.svg`, `next.svg`, `vercel.svg`, `window.svg`
- **내용**: `create-next-app`이 생성한 기본 에셋으로, 프로젝트에서 사용하지 않는다.
- **수정 방안**: 불필요한 SVG 파일을 삭제한다.

### L-2. globals.css 다크모드 불필요

- **파일**: `frontend/src/app/globals.css:15-20`
- **내용**: 다크모드 CSS 변수가 정의되어 있지만, `page.tsx`에서는 `bg-gray-50`, `bg-white` 등 Tailwind 유틸리티 클래스를 직접 사용한다. 다크모드 지원 계획이 없으므로 혼란을 유발한다.
- **수정 방안**: `@media (prefers-color-scheme: dark)` 블록을 제거한다.

### L-3. Frontend 기본 README.md

- **파일**: `frontend/README.md`
- **내용**: `create-next-app`이 자동 생성한 기본 README로, 프로젝트 고유 내용이 없다.
- **수정 방안**: 삭제하거나 프로젝트에 맞게 수정한다.

---

## 양호한 점

| 항목 | 평가 |
|------|------|
| 디렉토리 구조 | 설계 문서와 일치. `api/`, `core/`, `rag/`, `sync/` 패키지가 `__init__.py`와 함께 사전 생성됨 |
| Frontend Dockerfile | 멀티스테이지 빌드 (deps → builder → runner), non-root 사용자(`nextjs`), standalone 모드 — 프로덕션 베스트 프랙티스 준수 |
| Docker Compose 헬스체크 | 5개 서비스 모두 헬스체크 설정, `depends_on: condition`으로 시작 순서 보장 |
| pydantic-settings 활용 | `lru_cache`로 싱글톤 패턴 적용, `.env` 파일 자동 로딩 지원 |
| FastAPI lifespan | 현대적 startup/shutdown 패턴 사용 (deprecated `on_event` 대신 `asynccontextmanager`) |
| layout.tsx | `lang="ko"` 설정, 프로젝트명과 한국어 설명의 메타데이터 반영 |
| next.config.ts | `output: "standalone"` — Dockerfile의 `COPY .next/standalone`과 정확히 정합 |
| `.next/` 미커밋 | 빌드 아티팩트가 git에 포함되지 않음 |
| 환경 변수 분리 | `.env.example` 템플릿 제공, `.env`는 `.gitignore`로 제외 |

---

## 수정 이력

| 항목 | 상태 | 수정 내용 |
|------|------|-----------|
| C-1 | **수정 완료** | `docker-compose.yml` neo4j 서비스에 `NEO4J_AUTH` 환경 변수 추가 |
| C-2 | **수정 완료** | `config.py` CHROMA_PORT 기본값 8001 → 8000 |
| H-1 | **수정 완료** | `requirements.txt` 전체 패키지 최신 안정 버전으로 고정 (==) |
| H-2 | **수정 완료** | `config.py`에 CORS_ORIGINS 설정 추가, `main.py`에서 환경 변수 기반 CORS 로딩, `.env.example`에 CORS_ORIGINS 추가 |
| M-1 | **수정 완료** | `docker-compose.yml` version 필드 제거 |
| M-2 | **수정 완료** | `backend/.dockerignore`, `frontend/.dockerignore` 생성 |
| M-3 | **보류** | 개발 환경에서는 포트 노출이 필요하므로 현 상태 유지. 프로덕션 배포 시 docker-compose.override.yml로 분리 예정 |
| L-1 | **수정 완료** | `frontend/public/` 보일러플레이트 SVG 5개 삭제 |
| L-2 | **보류** | globals.css 다크모드 블록은 Phase 5(UI 개발) 시 정리 예정 |
| L-3 | **수정 완료** | `frontend/README.md` 삭제 |
