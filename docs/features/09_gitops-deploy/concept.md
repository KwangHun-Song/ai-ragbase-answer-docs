# GitOps Deploy — 컨셉 문서

## 개요

현재 이 프로젝트는 단일 서버에서 Docker Compose로 전체 스택을 운영한다.
코드 변경 시 수동으로 파일을 컨테이너에 복사하고 pycache를 제거한 뒤 재시작해야 한다.

사내 GitOps Deploy Platform(`gitops.treenod.com`)을 활용하면 GitHub 브랜치에 푸시하는 것만으로
빌드·보안 스캔·배포가 자동화된다.

단, 이 프로젝트는 ChromaDB(벡터 임베딩), PostgreSQL(메타데이터), Neo4j(그래프)라는
**영구 데이터가 누적되는 Stateful 서비스 3개**를 핵심으로 한다.
GitOps 플랫폼은 Stateless 앱 배포에 적합하므로 DB는 현재 서버에 유지하고,
Stateless 서비스인 **Frontend(Next.js)와 Backend(FastAPI)만 GitOps로 이전**한다.

---

## 핵심 기능

### 1. Frontend 자동 배포

Next.js 앱을 GitOps 플랫폼에 배포한다.

- GitHub `main` 브랜치 push → 자동 빌드 → 자동 배포
- 배포 주소: `ai-ragbase-frontend.ops.treetive.com`
- 환경변수 `NEXT_PUBLIC_BACKEND_URL`로 Backend 주소 주입

### 2. Backend 자동 배포

FastAPI 앱을 GitOps 플랫폼에 배포한다.

- 배포 주소: `ai-ragbase-backend.ops.treetive.com`
- DB 연결 정보는 GitOps 환경변수(시크릿)로 관리
- `/health` 엔드포인트는 이미 구현되어 있어 Health Check로 즉시 사용 가능

### 3. DB는 현재 서버 유지

PostgreSQL, ChromaDB, Neo4j는 현재 서버에서 계속 운영한다.

- ChromaDB: Confluence 전체 문서의 벡터 임베딩이 축적된 핵심 데이터
- 재배포 시 데이터 손실 없음
- Confluence 동기화(APScheduler/run_sync.py)도 현재 서버에서 유지

### 4. Dockerfile 작성

GitOps 플랫폼은 GitHub 코드를 클론해 Docker 이미지를 빌드한다.
현재 프로젝트에는 Dockerfile이 없으므로 Frontend/Backend 각각 작성한다.

---

## 동작 흐름

### 현재 (수동 배포)

```
코드 수정
  → docker cp 파일 컨테이너에 복사
  → pycache 제거
  → docker compose restart backend
  → 버전 확인
```

### 변경 후 (GitOps 자동 배포)

```
코드 수정 → git push main
  → GitOps 플랫폼 감지
  → GitHub 클론 → 보안 스캔 (Semgrep + Trivy + Claude AI) → Docker 이미지 빌드
  → Kubernetes에 롤링 배포
  → 완료 (Slack 알림)
```

### 인프라 구성

```
[현재 서버 — 유지]
  PostgreSQL :5432
  ChromaDB   :8001
  Neo4j      :7687

  Confluence 동기화 (APScheduler / run_sync.py)
        │ DB 연결
        ▼
[GitOps 플랫폼 — Kubernetes]
  FastAPI Backend  ─── ai-ragbase-backend.ops.treetive.com
        ▲
        │ API 호출
  Next.js Frontend ─── ai-ragbase-frontend.ops.treetive.com
```

---

## 주요 구성 요소

| 구성 요소 | 역할 | 변경 여부 |
|-----------|------|-----------|
| `backend/Dockerfile` | FastAPI 이미지 빌드 정의 | 신규 작성 |
| `frontend/Dockerfile` | Next.js 이미지 빌드 정의 | 신규 작성 |
| `backend/app/core/config.py` | 환경변수 기반 DB 연결 설정 확인 | 검토 |
| `docker-compose.yml` | 로컬 개발 환경 유지 (변경 없음) | 유지 |
| GitOps 환경변수 설정 | DB 연결 시크릿 관리 | GitOps 플랫폼 설정 |

---

## 비기능 요구사항

- **데이터 안전성**: ChromaDB 데이터는 현재 서버의 bind mount에 유지. GitOps 배포와 무관하게 보존
- **무중단 배포**: GitOps 플랫폼의 롤링 배포로 서비스 중단 없이 배포
- **롤백**: GitOps 플랫폼의 배포 히스토리에서 이전 버전으로 즉시 롤백 가능
- **보안**: API 키, DB 연결 정보는 GitOps 시크릿으로 관리 (코드에 포함하지 않음)
- **로컬 개발**: `docker-compose.yml`은 그대로 유지하여 로컬 개발 환경 영향 없음

---

## 범위 및 제한사항

### 포함 범위

- `backend/Dockerfile` 작성
- `frontend/Dockerfile` 작성
- GitOps 프로젝트 생성 및 환경변수 설정 가이드
- Backend config.py 환경변수 확인 및 필요 시 수정
- `.dockerignore` 작성 (빌드 최적화)

### 제외 범위

- DB 서비스(PostgreSQL, ChromaDB, Neo4j) GitOps 이전 — 데이터 영속성 문제로 제외
- Confluence 동기화 프로세스 이전 — long-running 작업으로 별도 검토 필요
- CI 테스트 자동화 — GitOps 빌드 파이프라인에 pytest 통합은 추후 검토
- 멀티 환경(staging/production) 분리 — 단일 환경으로 시작

### 알려진 제약

- GitOps(Kubernetes 클러스터)에서 현재 서버 DB 포트로 접근 가능한지 **사내 네트워크 방화벽 확인 필요**
- APScheduler가 Backend 컨테이너 안에서 실행되면, GitOps Backend와 현재 서버 `run_sync.py` 두 프로세스가 동시에 Confluence 동기화를 실행해 중복 쓰기가 발생할 수 있음
  → GitOps Backend 환경변수에 `DISABLE_SCHEDULER=true`를 설정하고 `main.py` lifespan에서 조건부 비활성화하여 해결. 동기화는 현재 서버 `run_sync.py`에서만 실행
