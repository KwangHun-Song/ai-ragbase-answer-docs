# GitOps Deploy — 설계 문서

## 시스템 아키텍처

### 변경 전후

```
[변경 전 — 단일 서버 Docker Compose]

현재 서버
  ├── postgres    (Docker)
  ├── chromadb    (Docker)
  ├── neo4j       (Docker)
  ├── backend     (Docker, bind mount)
  └── frontend    (Docker)

배포: docker cp + pycache 삭제 + restart


[변경 후 — 하이브리드]

현재 서버                         GitOps 플랫폼 (Kubernetes)
  ├── postgres  :5432   ◄──────── backend  (FastAPI)
  ├── chromadb  :8001   ◄──────┘  frontend (Next.js)
  ├── neo4j     :7687
  └── run_sync.py (크론)

배포: git push → 자동 빌드 → 자동 배포
```

---

## 기술 스택

| 구성 요소 | 기술 선택 | 선택 이유 |
|-----------|-----------|-----------|
| Backend 베이스 이미지 | `python:3.12-slim` | 경량 이미지, 보안 스캔(Trivy) 통과 가능성 높음 |
| Frontend 베이스 이미지 | `node:20-alpine` | 경량 Alpine 기반, 취약점 최소화 |
| Frontend 빌드 방식 | Multi-stage build (builder → runner) | 빌드 도구를 최종 이미지에서 제거, 이미지 크기 최소화 |
| Frontend 런타임 | `next.config.ts output: standalone` → `node server.js` | Node.js 서버 단독 실행 가능, `npm run start` 불필요 |
| Backend 런타임 | `uvicorn` (ASGI) | FastAPI 공식 권장 ASGI 서버 |
| DB 마이그레이션 | `entrypoint.sh` + `alembic upgrade head` | 컨테이너 시작 시 자동 적용, 수동 exec 불필요 |
| 배포 플랫폼 | GitOps Deploy Platform (`gitops.treenod.com`) | Kubernetes 기반 롤링 배포, 보안 스캔 내장 |
| 설정 관리 | GitOps 시크릿 / Build Argument | 코드에 시크릿 포함 방지 |

---

## Dockerfile 설계

### Backend Dockerfile

```dockerfile
# backend/Dockerfile
# build context: backend/
FROM python:3.12-slim

WORKDIR /app

# 의존성 먼저 복사 (레이어 캐시 활용)
COPY requirements.txt .
# chromadb(chroma-hnswlib)가 C++ 컴파일을 필요로 하므로 build-essential 설치 후 제거
RUN apt-get update && apt-get install -y --no-install-recommends build-essential \
    && pip install --no-cache-dir -r requirements.txt \
    && apt-get purge -y build-essential \
    && apt-get autoremove -y \
    && rm -rf /var/lib/apt/lists/*

# 앱 코드 복사
COPY app ./app
COPY alembic ./alembic
COPY alembic.ini .

# DB 마이그레이션 후 앱 실행
COPY entrypoint.sh .
RUN chmod +x entrypoint.sh

EXPOSE 8000

ENTRYPOINT ["./entrypoint.sh"]
```

**entrypoint.sh** (M-3: 컨테이너 시작 시 Alembic 마이그레이션 자동 실행):

```bash
#!/bin/sh
set -e
alembic upgrade head
exec uvicorn app.main:app --host 0.0.0.0 --port 8000
```

**설계 결정:**
- build context는 `backend/` 폴더 — COPY 경로는 `backend/` 기준 상대 경로 사용
  (docker-compose.yml: `context: ./backend`, GitOps: build context = `backend/`)
- `python:3.12-slim` 베이스 이미지 사용 (보안 스캔 통과 가능성 높음)
- 의존성 레이어를 앱 코드 레이어보다 먼저 배치 → 코드만 변경 시 pip install 생략
- `entrypoint.sh`로 DB 마이그레이션 자동 실행 후 uvicorn 기동
- `scripts/`, `docs/`, `tests/` 등은 `.dockerignore`로 제외

### Frontend Dockerfile

```dockerfile
# frontend/Dockerfile
# build context: frontend/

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

**설계 결정:**
- build context는 `frontend/` 폴더 — COPY 경로는 `frontend/` 기준 상대 경로 사용
- 3단계 Multi-stage build (deps → builder → runner): 의존성 캐시 분리 + 빌드 도구 제거 → 이미지 크기 최소화
- `next.config.ts`에 `output: 'standalone'` 이미 설정됨 → `server.js` 단독 실행 가능
- `node:20-alpine` 사용 → 경량 이미지, 보안 취약점 최소화
- 비특권 사용자 `nextjs` (uid 1001) 실행 → 컨테이너 보안 강화
- `NEXT_PUBLIC_BACKEND_URL`은 `ARG`로 빌드 타임에 주입 — GitOps 플랫폼에서 **Build Argument**로 설정해야 함 (런타임 환경변수로는 반영 안 됨)

### next.config.ts 확인

`frontend/next.config.ts`에 `output: 'standalone'`이 **이미 설정**되어 있어 수정 불필요.

```typescript
// frontend/next.config.ts (현재 상태 — 변경 없음)
const nextConfig: NextConfig = {
  output: "standalone",
};
```

---

## .dockerignore 설계

### backend/.dockerignore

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

### frontend/.dockerignore

```
node_modules/
.next/
.env
.env.*
*.md
```

---

## 환경변수 설계

### Backend 환경변수 (GitOps 시크릿으로 설정)

| 변수명 | 설명 | 예시 |
|--------|------|------|
| `POSTGRES_HOST` | PostgreSQL 호스트 | `서버IP` |
| `POSTGRES_PORT` | PostgreSQL 포트 | `5432` |
| `POSTGRES_DB` | DB명 | `ragbase` |
| `POSTGRES_USER` | DB 사용자 | `postgres` |
| `POSTGRES_PASSWORD` | DB 비밀번호 | `****` |
| `CHROMA_HOST` | ChromaDB 호스트 | `서버IP` |
| `CHROMA_PORT` | ChromaDB 외부 노출 포트 | `8100` (docker-compose.yml 호스트 포트 기준) |
| `NEO4J_URI` | Neo4j 연결 URI | `bolt://서버IP:7687` |
| `NEO4J_USER` | Neo4j 사용자 | `neo4j` |
| `NEO4J_PASSWORD` | Neo4j 비밀번호 | `****` |
| `OPENAI_API_KEY` | LLM API 키 | `****` |
| `OPENAI_BASE_URL` | LiteLLM 프록시 주소 | `https://litellm.treenod.com` |
| `CORS_ORIGINS` | 허용 Origin | `https://ai-ragbase-frontend.ops.treetive.com` |
| `DISABLE_SCHEDULER` | APScheduler 비활성화 | `true` |

> - `backend/app/core/config.py`의 `Settings` 클래스가 환경변수를 읽는 구조이므로 대부분 코드 수정 없이 적용된다.
> - `DISABLE_SCHEDULER=true` 설정 시 `main.py` lifespan에서 APScheduler를 실행하지 않는다 (중복 동기화 방지).
> - Confluence 관련 환경변수(`CONFLUENCE_BASE_URL`, `CONFLUENCE_API_TOKEN` 등)는 GitOps Backend에서 불필요 — 동기화는 현재 서버 `run_sync.py`에서만 실행.

### Frontend 환경변수 (GitOps **Build Argument**로 설정)

| 변수명 | 설명 | 예시 |
|--------|------|------|
| `NEXT_PUBLIC_BACKEND_URL` | Backend API 주소 | `https://ai-ragbase-backend.ops.treetive.com` |

> **주의**: `NEXT_PUBLIC_` 접두사 변수는 Next.js 빌드 시점에 JavaScript 번들에 하드코딩된다.
> GitOps 플랫폼에서 런타임 환경변수가 아닌 **Build Argument**로 설정해야 한다.
> Dockerfile에 `ARG NEXT_PUBLIC_BACKEND_URL`이 선언되어 있어 `--build-arg`로 주입된다.

---

## GitOps 프로젝트 설정

### Backend 프로젝트

| 항목 | 값 |
|------|----|
| 프로젝트명 | `ai-ragbase-backend` |
| GitHub 주소 | 현재 레포 |
| 브랜치 | `main` |
| Dockerfile 위치 | `backend/Dockerfile` |
| Build Context | `backend/` |
| 포트 | `8000` |
| Health Check 경로 | `/health` |

### Frontend 프로젝트

| 항목 | 값 |
|------|----|
| 프로젝트명 | `ai-ragbase-frontend` |
| GitHub 주소 | 현재 레포 |
| 브랜치 | `main` |
| Dockerfile 위치 | `frontend/Dockerfile` |
| Build Context | `frontend/` |
| 포트 | `3000` |
| Health Check 경로 | `/` |
| Build Argument | `NEXT_PUBLIC_BACKEND_URL=https://ai-ragbase-backend.ops.treetive.com` |

---

## 디렉토리 구조 변경

```
프로젝트 루트
  ├── backend/
  │   ├── Dockerfile          ← 신규
  │   ├── .dockerignore       ← 신규
  │   ├── app/
  │   └── requirements.txt
  ├── frontend/
  │   ├── Dockerfile          ← 신규
  │   ├── .dockerignore       ← 신규
  │   ├── next.config.ts      ← output: 'standalone' (기존 유지, 변경 없음)
  │   └── src/
  └── docker-compose.yml      ← 로컬 개발용, 변경 없음
```

---

## 영향 분석

| 항목 | 영향 |
|------|------|
| 로컬 개발 (docker-compose) | `backend/Dockerfile`, `frontend/Dockerfile` 신규 추가 → docker-compose가 이 파일로 빌드. `output: 'standalone'` 이미 설정되어 있어 frontend 동작 변화 없음. backend는 `./backend/app:/app/app` bind mount로 Dockerfile의 COPY가 덮어써짐 — 로컬 개발 편의 목적의 의도된 동작 |
| 기존 데이터 | DB는 현재 서버 유지 → ChromaDB 임베딩 손실 없음 |
| Confluence 동기화 | `DISABLE_SCHEDULER=true`로 GitOps Backend APScheduler 비활성화. `run_sync.py`는 현재 서버에서만 실행 |
| `version.py` 배포 | GitOps 자동 배포로 대체 → `docker cp` 불필요 |
| bind mount | GitOps 환경에서는 bind mount 없음 → 코드 수정 시 git push → 자동 재빌드·재배포 필요 |
| Alembic 마이그레이션 | `entrypoint.sh`가 컨테이너 시작 시 `alembic upgrade head` 자동 실행 |

---

## 알려진 제한사항 및 설계 결정

| 항목 | 결정 | 이유 |
|------|------|------|
| DB GitOps 이전 제외 | 현재 서버 유지 | ChromaDB 데이터 보존, Stateful 서비스 특성 |
| 모노레포 유지 | 단일 레포에서 Frontend/Backend 각각 배포 | 저장소 분리 불필요, Dockerfile 경로로 구분 |
| `output: standalone` | Next.js 빌드 시 활성화 | 최소 이미지로 단독 실행 가능 |
| 보안 스캔 대응 | `.env` 파일 `.dockerignore`에 포함 | 하드코딩 시크릿 방지 |
| APScheduler 유지 | Backend 배포 이후에도 현재 서버 cron 유지 | GitOps 컨테이너 재시작 시 sync 중단 방지 |
