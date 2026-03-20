# GitOps Deploy — 구현 가이드 (TRD)

> 코드 구현은 완료된 상태입니다. 이 문서는 실제 배포 적용을 위한 단계별 실행 가이드입니다.

---

## 선행 확인 (착수 전 필수)

### 1. 현재 서버 고정 IP 확보

GitOps 플랫폼(Kubernetes)이 현재 서버의 DB에 접근하려면 IP 주소가 바뀌지 않아야 합니다.
아래 중 하나를 먼저 완료한 후 진행하세요.

**방법 A — 사내 고정 IP 요청 (권장)**
인프라팀에 요청:
```
서버명/MAC 주소: (ipconfig /all 로 확인)
요청 내용: 해당 서버에 고정 내부 IP 할당 요청
필요 이유: Kubernetes 클러스터에서 해당 서버의 PostgreSQL(:5432),
           ChromaDB(:8100), Neo4j(:7687)에 안정적으로 접근해야 함
```

**방법 B — Cloudflare Tunnel (IT 지원 없이 직접 적용 가능)**
→ 아래 별도 섹션 참조

### 2. 방화벽 포트 개방 확인

GitOps 클러스터 → 현재 서버로 아래 포트 접근 가능 여부 확인 (인프라팀):

| 서비스 | 포트 |
|--------|------|
| PostgreSQL | 5432 |
| ChromaDB | 8100 |
| Neo4j Bolt | 7687 |

---

## Step 1. 로컬 빌드 검증

코드가 정상적으로 빌드되는지 확인합니다. **DB 데이터에 영향 없습니다.**

```bash
# 프로젝트 루트에서
docker compose up -d --build

# Backend 확인
curl http://localhost:8000/health
# 예상: {"status": "ok", "version": "1.11.0"}

# Frontend 확인 → 브라우저에서 http://localhost:3000 접속
# 질문 입력 후 답변 정상 확인
```

문제가 없으면 Step 2로 진행합니다.

---

## Step 2. GitHub에 코드 푸시

```bash
git push origin master
```

> GitOps 플랫폼은 `main` 브랜치를 감지합니다. 현재 브랜치가 `master`이면
> GitOps 프로젝트 설정에서 브랜치를 `master`로 맞추거나,
> GitHub에서 기본 브랜치를 `main`으로 변경하세요.

---

## Step 3. GitOps 플랫폼 Backend 프로젝트 설정

`gitops.treenod.com` 접속 → 새 프로젝트 생성

### 기본 설정

| 항목 | 값 |
|------|----|
| 프로젝트명 | `ai-ragbase-backend` |
| GitHub 레포 | 현재 레포 |
| 브랜치 | `main` (또는 `master`) |
| Dockerfile 위치 | `backend/Dockerfile` |
| Build Context | `backend/` |
| 포트 | `8000` |
| Health Check 경로 | `/health` |

### 환경변수 설정 (시크릿)

아래 값을 GitOps 플랫폼의 환경변수(시크릿) 설정 화면에 입력합니다.
`서버IP` 부분은 Step 1에서 확보한 고정 IP 또는 Cloudflare 터널 주소로 변경합니다.

| 변수명 | 값 |
|--------|----|
| `POSTGRES_HOST` | 서버IP |
| `POSTGRES_PORT` | `5432` |
| `POSTGRES_DB` | `ragbase` |
| `POSTGRES_USER` | `postgres` |
| `POSTGRES_PASSWORD` | (실제 비밀번호) |
| `CHROMA_HOST` | 서버IP |
| `CHROMA_PORT` | `8100` |
| `NEO4J_URI` | `bolt://서버IP:7687` |
| `NEO4J_USER` | `neo4j` |
| `NEO4J_PASSWORD` | (실제 비밀번호) |
| `OPENAI_API_KEY` | (API 키) |
| `OPENAI_BASE_URL` | `https://litellm.treenod.com` |
| `CORS_ORIGINS` | `https://ai-ragbase-frontend.ops.treetive.com` |
| `DISABLE_SCHEDULER` | `true` ← **반드시 설정** |

설정 완료 후 배포 시작.

### Backend 배포 확인

```bash
curl https://ai-ragbase-backend.ops.treetive.com/health
# 예상: {"status": "ok", "version": "1.11.0"}
```

---

## Step 4. GitOps 플랫폼 Frontend 프로젝트 설정

### 기본 설정

| 항목 | 값 |
|------|----|
| 프로젝트명 | `ai-ragbase-frontend` |
| GitHub 레포 | 현재 레포 |
| 브랜치 | `main` (또는 `master`) |
| Dockerfile 위치 | `frontend/Dockerfile` |
| Build Context | `frontend/` |
| 포트 | `3000` |
| Health Check 경로 | `/` |

### Build Argument 설정

> ⚠️ 런타임 환경변수가 아닌 **빌드 인수(Build Argument)**로 설정해야 합니다.

| 변수명 | 값 |
|--------|----|
| `NEXT_PUBLIC_BACKEND_URL` | `https://ai-ragbase-backend.ops.treetive.com` |

설정 완료 후 배포 시작.

### Frontend 배포 확인

브라우저에서 `https://ai-ragbase-frontend.ops.treetive.com` 접속
→ 질문 입력 → SSE 스트리밍 답변 확인

---

## Step 5. E2E 최종 검증

- [ ] `/health` 응답 확인 (버전 일치)
- [ ] 질문 입력 → 답변 스트리밍 정상
- [ ] 출처 링크 정상 노출
- [ ] 설정 탭 열림 확인
- [ ] 히스토리 탭 기록 확인
- [ ] 로컬 서버 DB 데이터 유지 확인 (기존 질문 기록 등)

---

## 이후 코드 배포 방법

GitOps 설정 이후 코드 변경은 git push만으로 자동 배포됩니다.

```bash
# 기존 방법 (더 이상 필요 없음)
MSYS_NO_PATHCONV=1 docker cp backend/app/... ai-ragbase-answer-backend-1:/app/...

# 새 방법
git add .
git commit -m "fix: ..."
git push origin main
# → GitOps 자동 빌드 → 자동 배포 (수 분 소요)
```

---

## 로컬 서버 재시작 시

로컬 서버가 재시작되거나 절전 해제 후 `docker compose up -d`를 실행하면 됩니다.
GitOps Backend는 자동으로 DB 재연결을 시도합니다.

```bash
docker compose up -d
```

> **고정 IP 사용 시**: IP가 동일하므로 자동 복구됩니다.
> **동적 IP 환경**: IP가 바뀌면 GitOps 환경변수를 수동으로 업데이트해야 합니다.

---

## 문제 발생 시 롤백

GitOps 플랫폼 UI → 해당 프로젝트 → 배포 히스토리 → 이전 버전 선택 → 롤백.

코드 레벨 롤백:
```bash
git revert HEAD
git push origin main
```

---

## Cloudflare Tunnel 설정 방법 (선택)

고정 IP를 확보하지 않고 Cloudflare Tunnel을 사용할 경우.

### 설치 (현재 서버에서 실행)

```bash
# Windows 서버의 경우 PowerShell (관리자)
winget install --id Cloudflare.cloudflared

# cloudflare 계정 로그인 (무료)
cloudflared tunnel login

# 터널 생성
cloudflared tunnel create ai-ragbase-db

# 설정 파일 생성 (~/.cloudflared/config.yml)
# 아래 내용으로 파일 저장:
```

```yaml
tunnel: ai-ragbase-db
credentials-file: C:\Users\User\.cloudflared\<tunnel-id>.json

ingress:
  - hostname: ragbase-postgres.example.com
    service: tcp://localhost:5432
  - hostname: ragbase-chroma.example.com
    service: tcp://localhost:8100
  - hostname: ragbase-neo4j.example.com
    service: tcp://localhost:7687
  - service: http_status:404
```

```bash
# 터널 실행
cloudflared tunnel run ai-ragbase-db
```

각 `hostname`을 GitOps 환경변수의 `POSTGRES_HOST`, `CHROMA_HOST`, `NEO4J_URI`에 사용합니다.

> **참고**: TCP 터널은 Cloudflare Teams(Zero Trust) 무료 플랜에서 지원됩니다.
