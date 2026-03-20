# GitOps Deploy — 설계 검증

---

## 검증 요약

| 항목 | 결과 |
|------|------|
| 이전 리뷰 이슈 반영 | **5/5 해결** |
| 소스 코드 ↔ 설계 일관성 | **불일치 3건** |
| 개발 프로세스 ↔ 설계 일관성 | **양호 (사전 확인 표 오류 2건)** |
| 기술적 위험 | **High 1건, Medium 2건** |
| 구현 착수 가능 여부 | **가능 (H-1 선행 검증 필요)** |

---

## 1. 이전 리뷰 이슈 반영 검증

| 이슈 | 내용 | 반영 여부 |
|------|------|-----------|
| H-1 | build context 불명확 | ✅ design.md에 `Build Context: backend/`, `frontend/` 명시, COPY 경로도 수정됨 |
| M-1 | NEXT_PUBLIC_ 빌드 타임 변수 | ✅ `ARG NEXT_PUBLIC_BACKEND_URL` + Build Argument 가이드 명시 |
| M-2 | APScheduler 중복 실행 | ✅ `DISABLE_SCHEDULER=true` + lifespan 조건부 비활성화 설계 반영 |
| M-3 | Alembic 마이그레이션 실행 방법 | ✅ `entrypoint.sh`로 자동 실행 설계 |
| M-4 | next.config.ts standalone 로컬 영향 | ✅ "이미 설정됨, 변경 없음"으로 명시 |
| L-1 | 기술 스택 섹션 누락 | ✅ design.md에 기술 스택 섹션 추가됨 |

---

## 2. 소스 코드 ↔ 설계 불일치

### [H-1] `chromadb==1.5.1` — `python:3.12-slim`에서 빌드 실패 가능

**`backend/requirements.txt`**:
```
chromadb==1.5.1
```

`chromadb` 패키지는 내부적으로 `chroma-hnswlib`를 포함하며, 이 패키지는 **C++ 컴파일**이 필요하다.
`python:3.12-slim`은 `build-essential`, `gcc`, `g++` 등의 빌드 도구가 없어 `pip install` 단계에서 실패한다.

**오류 예시**:
```
error: command '/usr/bin/gcc' failed with exit code 1
```

**수정 방향**: Dockerfile에 빌드 도구 설치 후 제거 레이어 추가:
```dockerfile
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && pip install --no-cache-dir -r requirements.txt \
    && apt-get purge -y build-essential \
    && apt-get autoremove -y \
    && rm -rf /var/lib/apt/lists/*
```
또는 `python:3.12` (non-slim) 베이스 이미지 사용 검토.

> **로컬 빌드 검증 필수**: Dockerfile 작성 전 `docker build -f backend/Dockerfile backend/` 실행으로 반드시 확인할 것.

---

### [M-1] ChromaDB 포트 불일치 — config.py 기본값 vs 설계 vs docker-compose

세 곳의 포트 값이 다르다:

| 위치 | 포트 값 |
|------|---------|
| `config.py` `CHROMA_PORT` 기본값 | `8000` |
| design.md 환경변수 예시 | `8001` |
| `docker-compose.yml` chromadb 호스트 포트 | `8100` |

**현재 동작 분석**:
- 로컬에서 Backend 컨테이너는 Docker 네트워크를 통해 `chromadb:8000` (컨테이너 내부 포트)으로 접근함
- 외부(호스트)에서는 `:8100`으로 접근

**GitOps Backend가 현재 서버의 ChromaDB에 접근할 때** 사용해야 하는 포트는 현재 서버에서 ChromaDB가 노출하는 **외부 포트**다. docker-compose.yml 기준으로 `8100`이다.

설계 문서의 `8001`은 근거가 없으며 실제 포트와 다를 수 있다.

**수정 방향**: design.md 환경변수 표에서 `CHROMA_PORT` 예시 값을 `8100` (또는 "현재 서버 ChromaDB 외부 노출 포트 — 실제 값 확인 필요")으로 수정.

---

### [M-2] `main.py` `DISABLE_SCHEDULER` — 이미 구현 완료

**`backend/app/main.py` 실제 코드 (62~69번 줄)**:
```python
scheduler_enabled = os.getenv("DISABLE_SCHEDULER", "").lower() != "true"
if scheduler_enabled:
    init_scheduler()
...
if scheduler_enabled:
    shutdown_scheduler()
```

**development_process.md 사전 확인 사항**:
```
backend/app/main.py — DISABLE_SCHEDULER 처리   ❌ 없음   신규 작성
```

이미 구현되어 있으므로 **T6 태스크는 불필요**하다. 사전 확인 표의 상태 오류.

또한 `import os`도 `main.py` 4번 줄에 이미 있어 추가 불필요.

---

## 3. 개발 프로세스 ↔ 설계 일관성

### 이미 완료된 항목 (사전 확인 표 오류)

| 항목 | development_process.md 표기 | 실제 상태 |
|------|---------------------------|-----------|
| `backend/app/main.py — DISABLE_SCHEDULER` | ❌ 없음 | ✅ 이미 구현됨 |
| `frontend/Dockerfile` | ⚠️ 수정 필요 | ✅ ARG/ENV 이미 포함된 완성 파일 존재 |
| `next.config.ts output: standalone` | ✅ 이미 설정됨 | ✅ 확인됨 |
| `config.py 환경변수 기반 설정` | ✅ 이미 적용됨 | ✅ pydantic-settings 확인됨 |

**실질적으로 남은 작업**:
- T1: `backend/.dockerignore` 작성
- T2: `backend/entrypoint.sh` 작성
- T3: `backend/Dockerfile` 수정 (기존 파일 있음, 설계대로 변경)
- T4: `frontend/.dockerignore` 작성
- ~~T5: frontend/Dockerfile 수정~~ → **이미 완료**
- ~~T6: main.py DISABLE_SCHEDULER~~ → **이미 완료**

### [L-1] docker-compose.yml backend bind mount와 Dockerfile COPY 공존

`docker-compose.yml`:
```yaml
volumes:
  - ./backend/app:/app/app   # 호스트 코드로 덮어씀
```

로컬에서는 Dockerfile의 `COPY app ./app`으로 복사된 코드가 bind mount로 덮어써진다.
이는 의도된 동작(로컬 개발 편의)이지만, 설계 문서 영향 분석에 명시되어 있지 않다.

GitOps 환경에서는 bind mount가 없으므로 Dockerfile의 COPY가 그대로 사용된다 — 정상 동작.

---

## 4. 잘 설계된 부분

**소스 코드와 설계가 일치하는 항목**:

| 항목 | 확인 내용 |
|------|-----------|
| `main.py` DISABLE_SCHEDULER | 설계 코드와 실제 구현 완전 일치 |
| `next.config.ts` `output: "standalone"` | 이미 설정됨 — 추가 작업 불필요 |
| `frontend/Dockerfile` ARG/ENV 처리 | 설계와 동일한 3-stage + build-arg 패턴 |
| `config.py` 환경변수 구조 | pydantic-settings 기반, 설계의 모든 변수명 일치 |
| `docker-compose.yml` build context | `context: ./backend`, `context: ./frontend` — 설계와 일치 |
| `CORS_ORIGINS` 처리 | `split(",")` 방식으로 복수 origin 지원 |
| `import os` | main.py 상단에 이미 존재 |

---

## 5. 착수 전 확인 및 조치 사항

| 우선순위 | 항목 | 조치 |
|----------|------|------|
| **필수** | `chromadb` slim 이미지 빌드 가능 여부 | 로컬에서 `docker build -f backend/Dockerfile backend/` 로 선행 검증. 실패 시 build-essential 추가 또는 non-slim 이미지로 교체 |
| **필수** | 현재 서버 ChromaDB 외부 포트 확인 | docker-compose.yml 기준 `8100`, 실제 방화벽 개방 포트 확인 후 GitOps 환경변수 `CHROMA_PORT` 값 결정 |
| **선행** | 사내 네트워크 방화벽 확인 | GitOps 클러스터 → 현재 서버 `:5432`, `:8100`(ChromaDB 실제 포트), `:7687` 접근 가능 여부 |
| 권장 | development_process.md 사전 확인 표 수정 | T5, T6 완료 상태로 업데이트 |
| 권장 | design.md `CHROMA_PORT` 예시값 수정 | `8001` → `8100` 또는 실제 포트 |
