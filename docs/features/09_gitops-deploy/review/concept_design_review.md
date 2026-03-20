# GitOps Deploy — 컨셉/설계 리뷰

---

## 검토 요약

| 항목 | 결과 |
|------|------|
| 컨셉 문서 필수 섹션 | **충족** |
| 설계 문서 필수 섹션 | **미흡 (기술 스택 섹션 누락)** |
| 컨셉 ↔ 설계 일관성 | **양호 (경미한 모호성 1건)** |
| 기술적 위험 | **High 1건, Medium 3건** |
| 개발 착수 가능 여부 | **가능 (선행 확인 필요)** |

---

## 1. 문서 컨벤션 준수 검토

### concept.md

| 필수 섹션 | 존재 여부 |
|-----------|-----------|
| 개요 | ✅ |
| 핵심 기능 | ✅ |
| 동작 흐름 | ✅ |
| 주요 구성 요소 | ✅ |
| 비기능 요구사항 | ✅ |
| 범위 및 제한사항 | ✅ |

### design.md

| 필수 섹션 | 존재 여부 |
|-----------|-----------|
| 시스템 아키텍처 | ✅ |
| 기술 스택 | ❌ 누락 |
| API 설계 | — (신규 API 없음, 생략 허용) |
| 디렉토리 구조 | ✅ |

**[L-1]** 설계 문서에 "기술 스택" 섹션이 없다. 사용하는 베이스 이미지(python:3.12-slim, node:20-alpine), 런타임(uvicorn, node standalone), Kubernetes 등 핵심 기술 선택 근거를 한 곳에서 확인할 수 없다. 추가 권장.

---

## 2. 기술 이슈

### [H-1] Dockerfile COPY 경로와 build context 불일치 위험

**설계 문서 Backend Dockerfile:**
```dockerfile
COPY backend/requirements.txt .
COPY backend/app ./app
COPY backend/alembic ./alembic
COPY backend/alembic.ini .
```

**설계 문서 Frontend Dockerfile:**
```dockerfile
COPY frontend/package*.json ./
COPY frontend/ .
```

Dockerfile 안의 `COPY` 경로는 **build context가 프로젝트 루트**일 때만 유효하다.
GitOps 플랫폼이 `docker build -f backend/Dockerfile .` (루트 기준)로 빌드하면 정상 동작하지만,
`docker build backend/` (backend 폴더 기준)로 빌드하면 `backend/requirements.txt`가 존재하지 않아 빌드 실패한다.

**설계에 build context 명시가 없어 GitOps 플랫폼 설정 시 오판 위험이 있다.**

`.dockerignore` 위치도 build context에 의존한다. design.md에서 `backend/.dockerignore`로 명시했으나, build context가 루트이면 루트에 `.dockerignore`가 있어야 효과적이다.

**수정 방향:**
design.md "GitOps 프로젝트 설정" 섹션에 다음 명시 필요:
```
Build Context: 프로젝트 루트 (/)
Dockerfile 위치: backend/Dockerfile
```
또는 Dockerfile 경로를 build context 기준으로 수정:
```dockerfile
# build context가 backend/ 인 경우
COPY requirements.txt .
COPY app ./app
```

---

### [M-1] `NEXT_PUBLIC_` 환경변수 — 런타임이 아닌 빌드 타임에 번들링

**설계 문서:**
```
Frontend 환경변수: NEXT_PUBLIC_BACKEND_URL → GitOps 환경변수로 설정
```

`NEXT_PUBLIC_` 접두사가 붙은 환경변수는 Next.js 빌드 시점에 JavaScript 번들에 하드코딩된다.
GitOps에서 "환경변수"로 설정해도 **빌드 실행 시점에 해당 값이 주입되어야** 하며, 컨테이너 런타임에 주입해도 반영되지 않는다.

즉, 같은 Docker 이미지를 환경변수만 다르게 설정해도 Backend URL이 바뀌지 않는다.

**GitOps 플랫폼이 빌드 시 환경변수를 `ARG`로 주입하는지, 아니면 런타임 환경변수로만 주입하는지 확인이 선행되어야 한다.**

확인 방법:
1. GitOps 플랫폼 빌드 파이프라인에서 `--build-arg` 지원 여부 확인
2. 지원한다면 Dockerfile에 `ARG NEXT_PUBLIC_BACKEND_URL` 추가 필요

---

### [M-2] APScheduler 중복 실행 가능성

**concept.md 알려진 제약:**
> "APScheduler가 Backend 컨테이너 안에서 실행되면 Kubernetes가 컨테이너 재시작 시 진행 중인 sync가 중단될 수 있음 → 현재는 현재 서버에서 run_sync.py를 직접 실행하므로 영향 없음"

그러나 현재 아키텍처에서 **APScheduler는 FastAPI lifespan 이벤트로 Backend 앱 안에서 실행**된다.
Backend를 GitOps로 배포하면 Kubernetes의 FastAPI 컨테이너 내부에서도 APScheduler가 실행된다.

결과적으로:
- 현재 서버의 `run_sync.py` (cron)
- GitOps Backend의 APScheduler

두 프로세스가 동시에 Confluence 동기화를 실행하여 PostgreSQL/ChromaDB/Neo4j에 중복 쓰기가 발생할 수 있다.

**해결 방안 중 하나를 설계에 명시 필요:**
- GitOps Backend 환경변수에 `DISABLE_SCHEDULER=true` 추가 → lifespan에서 조건부 스케줄러 비활성화
- 또는 현재 서버 `run_sync.py` cron을 제거하고 GitOps Backend APScheduler만 사용 (단, 재시작 시 sync 중단 감수)

---

### [M-3] Alembic 마이그레이션 실행 방법 미명시

**설계 문서 Backend Dockerfile:**
```dockerfile
COPY backend/alembic ./alembic
COPY backend/alembic.ini .
```
```dockerfile
CMD ["uvicorn", "app.main:app", ...]
```

Alembic 파일이 이미지에 포함되어 있으나, `CMD`는 uvicorn만 실행한다.
신규 스키마 변경이 있을 때 GitOps 환경에서 `alembic upgrade head`를 어떻게 실행하는지 명시되지 않았다.

**선택지:**
1. **수동 실행**: GitOps 플랫폼의 터미널/exec 기능으로 직접 실행 (현재 방식과 동일)
2. **entrypoint.sh 스크립트**: 컨테이너 시작 시 자동 실행
   ```bash
   #!/bin/sh
   alembic upgrade head
   exec uvicorn app.main:app --host 0.0.0.0 --port 8000
   ```

어느 방법을 선택하든 design.md에 명시 필요.

---

## 3. 컨셉 ↔ 설계 일관성 검토

### [M-4] next.config.ts `output: 'standalone'` 변경의 로컬 개발 영향

**design.md 영향 분석:**
> "로컬 개발: docker-compose.yml 그대로 유지 → 영향 없음"

그러나 `next.config.ts`에 `output: 'standalone'`을 추가하면 Next.js 빌드 출력 구조가 바뀐다.
`docker-compose.yml`에서 frontend 이미지가 `npm run build` + `npm run start`로 실행된다면,
standalone 모드 이후 `npm run start` 대신 `node .next/standalone/server.js`를 사용해야 할 수 있다.

현재 `docker-compose.yml`의 frontend 서비스 CMD를 확인하고, 변경이 필요한지 검토 후 영향 분석에 반영 필요.

### [L-2] `CONFLUENCE_URL` / `CONFLUENCE_TOKEN` 환경변수 필요성 불명확

**design.md Backend 환경변수 목록:**
```
CONFLUENCE_URL, CONFLUENCE_TOKEN
```

concept.md에서 "Confluence 동기화는 현재 서버에서 유지"라고 했는데, GitOps Backend 컨테이너에 Confluence 관련 환경변수가 필요한 이유가 명시되지 않았다.

APScheduler가 GitOps Backend 안에서도 실행된다면 필요하다. 그러나 이를 명시하지 않으면 환경변수 목록만 보고 혼란이 발생할 수 있다.

**M-2(APScheduler 중복 실행) 결정과 연계하여 정리 필요:**
- GitOps Backend에서 APScheduler를 비활성화하기로 결정 → `CONFLUENCE_URL`, `CONFLUENCE_TOKEN` 불필요
- GitOps Backend에서도 APScheduler 실행 → 필요, 중복 실행 방지 방안 병행

---

## 4. 잘 설계된 부분

- **모노레포 단일 레포 유지**: 저장소 분리 없이 Dockerfile 경로로 Frontend/Backend 구분하는 결정 합리적
- **Multi-stage build (Frontend)**: builder / runner 분리로 이미지 최소화, 보안 취약점 감소
- **`.dockerignore`에 `.env` 포함**: 하드코딩 시크릿 빌드 이미지 포함 방지
- **DB GitOps 제외 결정**: ChromaDB 데이터 보존 및 Stateful 서비스 특성을 고려한 명확한 범위 설정
- **`/health` 엔드포인트 활용**: 기존 구현된 엔드포인트를 Health Check로 즉시 재활용
- **`python:3.12-slim` / `node:20-alpine`**: 경량·보안 이미지 선택

---

## 5. 착수 전 확인 필요 사항

| # | 확인 항목 | 이유 |
|---|-----------|------|
| 1 | GitOps 플랫폼의 build context 설정 방식 | H-1: Dockerfile COPY 경로 결정 |
| 2 | GitOps 플랫폼의 빌드 타임 환경변수(`--build-arg`) 지원 여부 | M-1: `NEXT_PUBLIC_BACKEND_URL` 주입 방법 |
| 3 | APScheduler GitOps Backend 실행 여부 결정 | M-2: 중복 동기화 방지 / M-4: CONFLUENCE 환경변수 필요성 |
| 4 | 현재 서버 → GitOps 네트워크 방화벽 (DB 포트 개방 여부) | concept.md 알려진 제약 |
| 5 | `docker-compose.yml` frontend 서비스 CMD 확인 | M-4: standalone 변경 영향 |
