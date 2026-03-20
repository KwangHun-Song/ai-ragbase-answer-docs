# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 절대 금지 명령어 (데이터 영구 삭제)

아래 명령어는 ChromaDB/PostgreSQL/Neo4j의 named volume을 완전히 삭제한다. **절대 실행 금지.**

```bash
# NEVER RUN
docker compose down -v
docker volume rm ai-ragbase-answer_chroma_data
docker volume rm ai-ragbase-answer_postgres_data
docker volume rm ai-ragbase-answer_neo4j_data
```

컨테이너 재시작이 필요할 때는 반드시 볼륨을 유지하는 명령어 사용:
```bash
docker compose restart backend      # 재시작 (볼륨 유지)
docker compose up -d backend        # 재생성 (볼륨 유지)
docker compose down                 # 중지 (-v 없이, 볼륨 유지)
```

### ChromaDB 데이터 경로

ChromaDB 컨테이너는 `/data`에 데이터를 저장한다 (기본 persist 경로).
docker-compose.yml에서 `./data/chroma:/data`로 bind mount되어 있으므로
컨테이너가 재생성되어도 `./data/chroma/`에 데이터가 유지된다.

### 데이터 백업 / 복원

```bash
# ChromaDB 백업 (컨테이너 실행 중)
MSYS_NO_PATHCONV=1 docker cp ai-ragbase-answer-chromadb-1:/data/. ./backups/chroma_$(date +%Y%m%d_%H%M)

# PostgreSQL 백업
docker run --rm -v ai-ragbase-answer_postgres_data:/data -v "$(pwd)/backups":/backup alpine tar czf /backup/postgres_$(date +%Y%m%d).tar.gz -C /data .

# ChromaDB 복원 (컨테이너 재생성 전에 data/chroma에 복사)
cp -r ./backups/chroma_YYYYMMDD_HHMM/. ./data/chroma/
docker compose up -d   # 컨테이너가 ./data/chroma를 /data로 마운트해서 자동 복원

# PostgreSQL 복원 (docker compose down 후 실행)
docker run --rm -v ai-ragbase-answer_postgres_data:/data -v "$(pwd)/backups":/backup alpine sh -c "cd /data && tar xzf /backup/postgres_YYYYMMDD.tar.gz"
docker compose up -d
```

## Commands

### 전체 스택 실행
```bash
docker compose up -d
```
서비스 기동 순서: postgres → chromadb → neo4j → backend → frontend

### 백엔드 테스트
```bash
# 컨테이너 내부
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c "cd /app && python -m pytest backend/tests/ -v"

# 단일 테스트 파일
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c "cd /app && python -m pytest backend/tests/test_api.py -v"

# 로컬 (requirements-dev.txt 설치 후)
cd backend && python -m pytest tests/ -v
```

### 프론트엔드 개발
```bash
cd frontend && npm run dev    # 개발 서버 (localhost:3000)
cd frontend && npm run build  # 프로덕션 빌드
cd frontend && npm run lint   # ESLint
npx playwright test           # E2E 테스트
```

### DB 마이그레이션
```bash
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c "cd /app && alembic upgrade head"
```

### 컨테이너에 파일 배포 (Windows Git Bash 필수 패턴)
```bash
# MSYS_NO_PATHCONV=1 없으면 경로 변환 버그 발생
MSYS_NO_PATHCONV=1 docker cp backend/app/rag/pipeline.py ai-ragbase-answer-backend-1:/app/app/rag/pipeline.py
# 배포 후 반드시 pycache 제거
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c "find /app -name '*.pyc' -delete; find /app -name '__pycache__' -type d -exec rm -rf {} + 2>/dev/null; echo done"
```

### 수동 동기화 실행
```bash
MSYS_NO_PATHCONV=1 docker exec -d ai-ragbase-answer-backend-1 bash -c "python -u /app/scripts/run_sync.py > /app/logs/sync.log 2>&1"
```

## 버전 관리 규칙

**코드 수정 후 컨테이너 배포 시 반드시 `backend/app/version.py` 버전을 올린다.**

- PATCH: 버그 수정, 로그 추가
- MINOR: 성능 개선, 기능 추가
- MAJOR: 파이프라인 구조 변경

## 아키텍처

### 전체 흐름

```
Confluence → sync_space() → PostgreSQL (메타데이터)
                          → ChromaDB (벡터 임베딩)
                          → Neo4j (페이지 관계 그래프)

사용자 질문 → POST /api/ask → LangGraph Pipeline → SSE 스트리밍 → 브라우저
```

### LangGraph RAG 파이프라인 (`backend/app/rag/pipeline.py`)

4단계 에이전트 그래프 (최대 1회 재시도):

```
START → Analyzer → Retriever → Generator → Verifier → END
                                    ↑                    │
                                    └── (검증 실패 시 재시도) ┘
```

| 에이전트 | 파일 | 역할 |
|---|---|---|
| Analyzer | `agents/analyzer.py` | 질문 분류 → 검색 전략 결정 (`simple`/`hybrid`/`graph`/`multi_step`) |
| Retriever | `agents/retriever.py` | 전략에 따라 ChromaDB 벡터 검색 + Neo4j 그래프 탐색 |
| Generator | `agents/generator.py` | 검색 결과 기반 답변 생성 (실패 시 feedback 반영 재생성) |
| Verifier | `agents/verifier.py` | 답변이 출처에 근거하는지 검증 |

### 검색 전략별 동작

- `simple`: 벡터 검색만
- `hybrid` / `multi_step`: 벡터 검색 + Neo4j 그래프 탐색 (LINKS_TO, HAS_PARENT, HAS_LABEL)
- `graph`: 벡터 검색으로 시드 확보 후 그래프 탐색

### Confluence 동기화 파이프라인 (`backend/app/sync/scheduler.py`)

4단계:
1. **ConfluenceClient** (`sync/confluence_client.py`): 페이지 스텁 일괄 페치 → 본문 병렬 개별 페치 (Semaphore 10)
2. **변경 감지**: PostgreSQL `version`/`last_modified` 비교
3. **임베딩**: `chunker.py` → `embedder.py` → ChromaDB (Semaphore 10, 배치 100)
4. **그래프**: `graph_builder.py` → Neo4j (Page, Chunk 노드, LINKS_TO/HAS_PARENT/HAS_LABEL/HAS_CHUNK 엣지)

`SKIP_TITLE_PATTERNS`에 해당하는 페이지와 모든 하위 페이지는 동기화에서 제외됨(업무보고류).

### API 엔드포인트

- `POST /api/ask` — SSE 스트리밍 답변 (events: `token`, `sources`, `done`, `error`)
- `POST /api/sync` — 수동 동기화 트리거
- `GET /api/sync/status` — 마지막 동기화 상태
- `GET /health` — 헬스체크 (버전 포함)

SSE는 `BaseHTTPMiddleware` 호환 문제로 순수 ASGI `TraceIdMiddleware` 사용 (`main.py`).

### LLM / 임베딩 설정

OpenAI-compatible API를 `.env`의 `OPENAI_BASE_URL`로 라우팅 (실제로는 LiteLLM 프록시 → AWS Bedrock).
- 에이전트 모델: `gpt-5-mini` (analyzer, generator, verifier)
- 임베딩 모델: `text-embedding-3-small`

### 프론트엔드 (`frontend/src/`)

Next.js 앱. `lib/api.ts`의 `askQuestion()`이 `fetch` + `ReadableStream`으로 SSE를 직접 파싱 (EventSource는 GET 전용이라 사용 불가). 이벤트 구분자 LF/CRLF 양쪽 모두 처리.

### 테스트 구조

`backend/tests/conftest.py`에서 외부 인프라 전체 mock:
- `mock_chroma` — ChromaDB collection
- `mock_neo4j` — Neo4j session (async context manager)
- `mock_openai` — OpenAI AsyncClient
- `mock_pipeline` — run_pipeline 전체 대체
- `app` fixture — lifespan 패치 후 FastAPI 앱 반환 (테스트 간 pipeline singleton 초기화 포함)
