# GitOps Deploy — 개발 프로세스

## 사전 확인 사항

| 항목 | 상태 | 비고 |
|------|------|------|
| `frontend/next.config.ts` — `output: 'standalone'` | ✅ 이미 설정됨 | 수정 불필요 |
| `backend/app/core/config.py` — 환경변수 기반 설정 | ✅ 이미 적용됨 | pydantic-settings, 수정 불필요 |
| `backend/Dockerfile` | ⚠️ 수정 필요 | python:3.11→3.12, COPY . .→선택적 COPY, CMD→entrypoint |
| `backend/entrypoint.sh` | ❌ 없음 | 신규 작성 |
| `backend/.dockerignore` | ❌ 없음 | 신규 작성 |
| `frontend/Dockerfile` | ✅ 완료 | ARG/ENV NEXT_PUBLIC_BACKEND_URL 포함된 완성 파일 존재 |
| `frontend/.dockerignore` | ❌ 없음 | 신규 작성 |
| `backend/app/main.py` — DISABLE_SCHEDULER 처리 | ✅ 완료 | lifespan 조건부 처리 이미 구현됨 |

---

## 구현 태스크

### T1: backend/.dockerignore 작성

**파일**: `backend/.dockerignore` (신규)

```
__pycache__/
*.pyc
*.pyo
.pytest_cache/
tests/
.env
.env.*
data/
logs/
backups/
docs/
scripts/
```

---

### T2: backend/entrypoint.sh 작성

**파일**: `backend/entrypoint.sh` (신규)

컨테이너 시작 시 DB 마이그레이션을 자동 실행하고 uvicorn을 기동한다.

```bash
#!/bin/sh
set -e
alembic upgrade head
exec uvicorn app.main:app --host 0.0.0.0 --port 8000
```

---

### T3: backend/Dockerfile 작성

**파일**: `backend/Dockerfile` (신규)

build context는 `backend/` 폴더 — COPY 경로는 `backend/` 기준 상대 경로.

```dockerfile
FROM python:3.12-slim

WORKDIR /app

# 의존성 먼저 복사 (레이어 캐시 활용 — 코드 변경 시 pip install 재실행 방지)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 앱 코드 복사
COPY app ./app
COPY alembic ./alembic
COPY alembic.ini .

# entrypoint 복사 및 실행 권한 부여
COPY entrypoint.sh .
RUN chmod +x entrypoint.sh

EXPOSE 8000

ENTRYPOINT ["./entrypoint.sh"]
```

---

### T4: frontend/.dockerignore 작성

**파일**: `frontend/.dockerignore` (신규)

```
node_modules/
.next/
.env
.env.*
*.md
```

---

### T5: frontend/Dockerfile 수정

**파일**: `frontend/Dockerfile` (기존 파일에 ARG/ENV 추가)

기존 3-stage 구조(deps → builder → runner)에 빌드 타임 환경변수 주입 라인만 추가한다.

**변경 내용**: builder 스테이지의 `COPY . .` 이후, `RUN npm run build` 이전에 삽입:

```dockerfile
# NEXT_PUBLIC_ 변수는 빌드 타임에 번들링됨 — 런타임 주입 불가, Build Argument로 전달 필요
ARG NEXT_PUBLIC_BACKEND_URL
ENV NEXT_PUBLIC_BACKEND_URL=$NEXT_PUBLIC_BACKEND_URL
```

**최종 파일 전체**:

```dockerfile
# Stage 1: 의존성 설치 (캐시 최적화)
FROM node:20-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

# Stage 2: 빌드
FROM node:20-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

# NEXT_PUBLIC_ 변수는 빌드 타임에 번들링됨 — 런타임 주입 불가, Build Argument로 전달 필요
ARG NEXT_PUBLIC_BACKEND_URL
ENV NEXT_PUBLIC_BACKEND_URL=$NEXT_PUBLIC_BACKEND_URL

RUN npm run build

# Stage 3: 프로덕션 실행 (최소 이미지, 비특권 사용자)
FROM node:20-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production

RUN addgroup --system --gid 1001 nodejs && \
    adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000
ENV PORT=3000
ENV HOSTNAME="0.0.0.0"

CMD ["node", "server.js"]
```

**주의**: GitOps 플랫폼에서 `NEXT_PUBLIC_BACKEND_URL`을 **Build Argument**로 설정해야 한다.
런타임 환경변수로 설정하면 반영되지 않는다.

---

### T6: main.py — DISABLE_SCHEDULER 조건부 처리

**파일**: `backend/app/main.py`

APScheduler가 GitOps Backend와 현재 서버 `run_sync.py`에서 동시에 실행되어 중복 쓰기가 발생하는 것을 방지한다.
환경변수 `DISABLE_SCHEDULER=true` 설정 시 APScheduler를 실행하지 않는다.

**변경 내용** (`lifespan` 함수 내 `init_scheduler()` 호출 부분):

```python
import os

@asynccontextmanager
async def lifespan(app: FastAPI):
    setup_logging()
    from app.core.chroma import close_chroma, init_chroma
    from app.core.database import dispose_engine, init_engine
    from app.core.neo4j import close_driver, init_driver, init_schema
    from app.sync.scheduler import init_scheduler, shutdown_scheduler

    logger.info("Application startup: initializing resources")
    await init_engine()
    init_chroma()
    await init_driver()
    await init_schema()

    scheduler_enabled = os.getenv("DISABLE_SCHEDULER", "").lower() != "true"  # ← 추가
    if scheduler_enabled:                                                        # ← 추가
        init_scheduler()
    logger.info("Application startup: all resources initialized")
    yield
    logger.info("Application shutdown: releasing resources")
    if scheduler_enabled:                                                        # ← 추가
        shutdown_scheduler()
    await close_driver()
    close_chroma()
    await dispose_engine()
    logger.info("Application shutdown: complete")
```

`import os`는 파일 상단 표준 라이브러리 imports 섹션에 추가한다.

---

## 구현 순서

```
T1: backend/.dockerignore 작성   ┐
T2: backend/entrypoint.sh 작성   ├─ 병렬 작업 가능
T3: backend/Dockerfile 수정      │
T4: frontend/.dockerignore 작성  │
T5: frontend/Dockerfile 수정     ┘
T6: main.py DISABLE_SCHEDULER 처리
  ↓
로컬 빌드 검증
  ↓
버전 업 (version.py) + 커밋 → main 브랜치 push
  ↓
GitOps 프로젝트 설정 (아래 가이드 참조)
```

T1~T5는 병렬 작성 가능. T6는 별도 커밋 권장 (코드 변경 포함).

---

## 로컬 빌드 검증

파일 작성 후 반드시 로컬에서 빌드가 성공하는지 확인한다.

### Backend 빌드 검증

```bash
# backend/ 폴더를 빌드 컨텍스트로 사용
docker build -f backend/Dockerfile backend/ -t ai-ragbase-backend:local

# 빌드 성공 시 이미지 확인
docker images | grep ai-ragbase-backend
```

예상 출력:
```
ai-ragbase-backend   local   <image-id>   ...   ~500MB
```

### Frontend 빌드 검증

```bash
# NEXT_PUBLIC_BACKEND_URL을 build-arg로 주입
docker build \
  -f frontend/Dockerfile \
  --build-arg NEXT_PUBLIC_BACKEND_URL=https://ai-ragbase-backend.ops.treetive.com \
  frontend/ \
  -t ai-ragbase-frontend:local

docker images | grep ai-ragbase-frontend
```

예상 출력:
```
ai-ragbase-frontend   local   <image-id>   ...   ~200MB
```

### 빌드 실패 시 체크리스트

| 증상 | 원인 | 해결 |
|------|------|------|
| `COPY requirements.txt: not found` | 빌드 컨텍스트 경로 오류 | `docker build -f backend/Dockerfile backend/` 로 컨텍스트를 `backend/`로 지정 |
| `COPY package*.json: not found` | 컨텍스트 경로 오류 | `docker build -f frontend/Dockerfile frontend/` |
| `Cannot find module 'server.js'` | standalone 미설정 | `next.config.ts`의 `output: 'standalone'` 확인 |
| `pip install` 실패 | 패키지 없음 또는 버전 충돌 | `requirements.txt` 확인, 특정 패키지 버전 고정 |
| `alembic: not found` | entrypoint.sh 실행 권한 없음 | `RUN chmod +x entrypoint.sh` 포함 여부 확인 |

---

## 커밋

```bash
# Dockerfile + 설정 파일 커밋
git add backend/Dockerfile backend/entrypoint.sh backend/.dockerignore \
        frontend/Dockerfile frontend/.dockerignore
git commit -m "feat: Backend/Frontend Dockerfile 추가 (GitOps 배포 대비)"

# main.py 변경 별도 커밋
git add backend/app/main.py backend/app/version.py
git commit -m "feat: DISABLE_SCHEDULER 환경변수로 APScheduler 조건부 비활성화"
```

---

## GitOps 프로젝트 설정 가이드

코드 변경 없이 GitOps 플랫폼(`gitops.treenod.com`) UI에서 설정한다.

### Backend 프로젝트 생성

| 항목 | 값 |
|------|----|
| 프로젝트명 | `ai-ragbase-backend` |
| GitHub 레포 | 현재 레포 |
| 브랜치 | `main` |
| Dockerfile 위치 | `backend/Dockerfile` |
| Build Context | `backend/` |
| 포트 | `8000` |
| Health Check 경로 | `/health` |

**환경변수 (시크릿으로 설정)**:

| 변수명 | 값 |
|--------|----|
| `POSTGRES_HOST` | 현재 서버 IP |
| `POSTGRES_PORT` | `5432` |
| `POSTGRES_DB` | `ragbase` |
| `POSTGRES_USER` | `postgres` |
| `POSTGRES_PASSWORD` | (비밀번호) |
| `CHROMA_HOST` | 현재 서버 IP |
| `CHROMA_PORT` | `8100` (docker-compose.yml 호스트 포트 기준) |
| `NEO4J_URI` | `bolt://현재서버IP:7687` |
| `NEO4J_USER` | `neo4j` |
| `NEO4J_PASSWORD` | (비밀번호) |
| `OPENAI_API_KEY` | (API 키) |
| `OPENAI_BASE_URL` | `https://litellm.treenod.com` |
| `CORS_ORIGINS` | `https://ai-ragbase-frontend.ops.treetive.com` |
| `DISABLE_SCHEDULER` | `true` |

> Confluence 관련 환경변수는 불필요. 동기화는 현재 서버 `run_sync.py`에서만 실행.

### Frontend 프로젝트 생성

| 항목 | 값 |
|------|----|
| 프로젝트명 | `ai-ragbase-frontend` |
| GitHub 레포 | 현재 레포 |
| 브랜치 | `main` |
| Dockerfile 위치 | `frontend/Dockerfile` |
| Build Context | `frontend/` |
| 포트 | `3000` |
| Health Check 경로 | `/` |

**Build Argument** (런타임 환경변수가 아닌 빌드 인수로 설정):

| 변수명 | 값 |
|--------|----|
| `NEXT_PUBLIC_BACKEND_URL` | `https://ai-ragbase-backend.ops.treetive.com` |

---

## 네트워크 방화벽 확인 (사전 필수)

GitOps 플랫폼(Kubernetes 클러스터)에서 현재 서버 DB 포트로 접근 가능한지 확인한다.

```
GitOps 클러스터 → 현재 서버 :5432  (PostgreSQL)
GitOps 클러스터 → 현재 서버 :8001  (ChromaDB)
GitOps 클러스터 → 현재 서버 :7687  (Neo4j bolt)
```

인프라팀에 해당 포트 허용 요청 또는 VPN/사내망 접근 가능 여부 확인 후 진행.

---

## 배포 검증 체크리스트

### Backend

- [ ] GitOps 빌드 성공 (보안 스캔 통과 포함)
- [ ] `https://ai-ragbase-backend.ops.treetive.com/health` 응답 확인
  - 예상: `{"status": "ok", "version": "1.x.x"}`
- [ ] PostgreSQL / ChromaDB / Neo4j 연결 확인 (`/api/ask` 호출)
- [ ] APScheduler 미실행 확인 (로그에 `init_scheduler` 없음)

### Frontend

- [ ] GitOps 빌드 성공
- [ ] `https://ai-ragbase-frontend.ops.treetive.com` 접속 확인
- [ ] 질문 입력 → 답변 SSE 스트리밍 정상 동작 확인

### 롤백

배포 이상 시 GitOps 플랫폼 UI에서 이전 배포 버전 선택 → 롤백.

---

## 완료 기준

- [ ] `backend/Dockerfile` 로컬 빌드 성공
- [ ] `frontend/Dockerfile` 로컬 빌드 성공 (`--build-arg` 포함)
- [ ] `main.py` DISABLE_SCHEDULER 처리 완료
- [ ] 커밋 및 `main` 브랜치 push 완료
- [ ] GitOps 플랫폼에서 Backend 자동 빌드·배포 성공
- [ ] GitOps 플랫폼에서 Frontend 자동 빌드·배포 성공
- [ ] `/health` 엔드포인트 응답 확인
- [ ] 질문-답변 E2E 동작 확인
