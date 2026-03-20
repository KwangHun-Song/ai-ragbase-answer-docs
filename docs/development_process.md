# AI RAGBase Answer - 개발 프로세스 문서

## 태스크 의존성 다이어그램

```
Phase 0: 환경 설정
  T0 (환경 변수 및 인증 설정)

Phase 1: 프로젝트 부트스트랩
  T1 ─────────────────────────────────┐
  T2 (Backend scaffold) ──────────┐   │
  T3 (Frontend scaffold) ─── ... │   │
       [T0 이후, T1, T2, T3 병렬] │   │
                                  ▼   ▼
Phase 2: 데이터 레이어         T4, T5, T6
  T4 (PostgreSQL) ──────┐     [T4, T5, T6 병렬]
  T5 (ChromaDB) ────┐   │
  T6 (Neo4j) ───┐   │   │
                │   │   │
                ▼   ▼   ▼
Phase 3: Confluence 연동
  T7 (API 클라이언트) ── T4 의존
  T8 (청킹 파이프라인) ── T7 의존
  T9 (스케줄러) ────────── T7, T8 의존

Phase 4: RAG 파이프라인
  T10 (임베딩) ──── T5, T8 의존 ──┐
  T11 (그래프 구축) ── T6, T8 의존 ──┤ [T10, T11 병렬]
  T12 (벡터 검색) ── T10 의존 ──┐    │
  T13 (그래프 검색) ── T11 의존 ──┤   │ [T12, T13 병렬]
  T14 (AgentRAG) ── T12, T13 의존    │

Phase 5: API & UI
  T15 (Backend API) ── T14 의존 ──┐
  T16 (Frontend UI) ── T3 이후 착수 가능 ──┤ [T15, T16 병렬]
  T17 (연동) ── T15, T16 의존

Phase 6: 품질 보증
  T18 (로깅 및 모니터링) ── T17 의존 ──┐
  T19 (단위 테스트) ── T17 의존 ────────┤ [T18, T19 병렬]
  T20 (E2E 테스트) ── T18, T19 의존
  T21 (Docker 전체 구동) ── T20 의존
```

---

## Phase 0: 환경 설정

### T0. 환경 변수 및 인증 설정

- **예상 시간**: 15분
- **의존성**: 없음
- **병렬 가능**: 없음 (Phase 1의 선행 태스크)

#### 작업 계획

- `.env.example` 템플릿 작성 (필요한 환경 변수 목록화)
- OpenAI API 키, Confluence API Token, DB 접속 정보 등 정리
- `.env`를 `.gitignore`에 포함 확인

#### 생성 파일

- `.env.example` — 환경 변수 템플릿

#### 필요한 환경 변수

| 변수명 | 용도 |
|--------|------|
| `OPENAI_API_KEY` | OpenAI API 인증 |
| `OPENAI_BASE_URL` | OpenAI API 엔드포인트 (LiteLLM 프록시 등) |
| `CONFLUENCE_BASE_URL` | Confluence 서버 URL |
| `CONFLUENCE_USERNAME` | Confluence 사용자명 |
| `CONFLUENCE_API_TOKEN` | Confluence API 토큰 |
| `CONFLUENCE_SPACES` | 동기화 대상 스페이스 키 (콤마 구분) |
| `POSTGRES_*` | PostgreSQL 접속 정보 |
| `NEO4J_*` | Neo4j 접속 정보 |
| `CHROMA_HOST` / `CHROMA_PORT` | ChromaDB 접속 정보 |

#### 완료 테스트

- [ ] `.env.example` 파일에 모든 필수 환경 변수 포함 확인
- [ ] `.env`가 `.gitignore`에 포함되어 있는지 확인

---

## Phase 1: 프로젝트 부트스트랩

### T1. Docker Compose 인프라 구성

- **예상 시간**: 30분
- **의존성**: 없음
- **병렬 가능**: T2, T3과 병렬

#### 작업 계획

- Docker Compose 파일 작성 (Frontend, Backend, ChromaDB, PostgreSQL, Neo4j)
- 각 서비스의 포트, 볼륨, 네트워크 설정
- 환경 변수 관리 (.env 파일 템플릿)

#### 생성 파일

- `docker-compose.yml`
- `.env.example`

#### 핵심 설계 결정

- 서비스 간 통신은 Docker 내부 네트워크 사용
- 데이터 영속성을 위한 named volume 설정

#### 기술 스택

- Docker Compose v3.8+

#### 완료 테스트

- [ ] `docker compose up -d`로 전체 서비스 기동 확인
- [ ] 각 서비스 헬스체크 통과

---

### T2. Backend 프로젝트 스캐폴드

- **예상 시간**: 20분
- **의존성**: 없음
- **병렬 가능**: T1, T3과 병렬

#### 작업 계획

- FastAPI 프로젝트 구조 생성
- Uvicorn 설정, CORS 미들웨어
- 설정 관리 (pydantic-settings)
- Dockerfile 작성

#### 생성 파일

- `backend/app/main.py` — FastAPI 앱 진입점
- `backend/app/core/config.py` — 환경 변수 설정
- `backend/requirements.txt`
- `backend/Dockerfile`

#### 핵심 설계 결정

- pydantic-settings로 환경 변수 관리
- `/health` 엔드포인트 제공

#### 기술 스택

- FastAPI, Uvicorn, pydantic-settings

#### 완료 테스트

- [ ] `uvicorn app.main:app` 기동 확인
- [ ] `/health` 엔드포인트 200 응답
- [ ] `/docs` Swagger UI 접근 확인

---

### T3. Frontend 프로젝트 스캐폴드

- **예상 시간**: 20분
- **의존성**: 없음
- **병렬 가능**: T1, T2와 병렬

#### 작업 계획

- Next.js + TypeScript 프로젝트 생성 (App Router)
- Tailwind CSS 설정
- Dockerfile 작성
- 기본 레이아웃 구성

#### 생성 파일

- `frontend/src/app/layout.tsx` — 루트 레이아웃
- `frontend/src/app/page.tsx` — 메인 페이지
- `frontend/package.json`
- `frontend/Dockerfile`
- `frontend/tailwind.config.ts`

#### 핵심 설계 결정

- App Router 사용 (pages 디렉토리 아님)
- Server Components 기본, 필요 시 Client Components

#### 기술 스택

- Next.js 15+, TypeScript, Tailwind CSS

#### 완료 테스트

- [ ] `npm run dev`로 개발 서버 기동 확인
- [ ] 브라우저에서 기본 페이지 렌더링 확인

---

## Phase 2: 데이터 레이어

### T4. PostgreSQL 스키마 및 DB 모델

- **예상 시간**: 30분
- **의존성**: T1 (Docker Compose)
- **병렬 가능**: T5, T6과 병렬

#### 작업 계획

- SQLAlchemy 모델 정의 (문서 메타데이터, 동기화 이력, 질문 로그)
- Alembic 마이그레이션 설정
- 초기 마이그레이션 생성

#### 생성 파일

- `backend/app/models/` — SQLAlchemy 모델
- `backend/alembic/` — 마이그레이션 디렉토리
- `backend/alembic.ini`

#### 핵심 설계 결정

- 비동기 DB 접근 (asyncpg + SQLAlchemy async)
- 문서 테이블: page_id, space_key, title, url, last_synced, content_hash

#### 기술 스택

- SQLAlchemy 2.0+, asyncpg, Alembic

#### 완료 테스트

- [ ] Alembic 마이그레이션 실행 성공
- [ ] 테이블 생성 확인 (psql 또는 스크립트)

---

### T5. ChromaDB 설정

- **예상 시간**: 15분
- **의존성**: T1 (Docker Compose)
- **병렬 가능**: T4, T6과 병렬

#### 작업 계획

- ChromaDB 클라이언트 설정
- 컬렉션 생성 및 메타데이터 스키마 정의
- 연결 헬퍼 모듈

#### 생성 파일

- `backend/app/core/chroma.py` — ChromaDB 클라이언트 설정

#### 핵심 설계 결정

- HTTP 클라이언트 모드로 Docker 컨테이너 접근
- 컬렉션명: `confluence_chunks`

#### 기술 스택

- chromadb (Python client)

#### 완료 테스트

- [ ] ChromaDB 컨테이너 접속 확인
- [ ] 컬렉션 생성 및 테스트 문서 삽입/검색

---

### T6. Neo4j 설정

- **예상 시간**: 15분
- **의존성**: T1 (Docker Compose)
- **병렬 가능**: T4, T5와 병렬

#### 작업 계획

- Neo4j 드라이버 설정
- 노드/엣지 스키마 정의 (Page, Chunk, Space, Label)
- 인덱스 및 제약 조건 생성 스크립트

#### 생성 파일

- `backend/app/core/neo4j.py` — Neo4j 드라이버 설정
- `backend/app/core/neo4j_schema.cypher` — 스키마 초기화 쿼리

#### 핵심 설계 결정

- 비동기 드라이버 사용 (neo4j AsyncGraphDatabase)
- 노드 라벨: Page, Chunk, Space, Label

#### 기술 스택

- neo4j (Python async driver)

#### 완료 테스트

- [ ] Neo4j 컨테이너 접속 확인
- [ ] 테스트 노드/엣지 생성 및 조회

---

## Phase 3: Confluence 연동

### T7. Confluence REST API 클라이언트

- **예상 시간**: 40분
- **의존성**: T4 (PostgreSQL)
- **병렬 가능**: 없음 (T8의 선행 태스크)

#### 작업 계획

- Confluence REST API v2 클라이언트 구현
- 스페이스 목록 조회, 페이지 목록 조회, 페이지 본문 조회
- 인증 처리 (API Token + Basic Auth)
- 페이지 메타데이터를 PostgreSQL에 저장

#### 생성 파일

- `backend/app/sync/confluence_client.py` — API 클라이언트
- `backend/app/sync/models.py` — 동기화 관련 스키마

#### 핵심 설계 결정

- httpx 비동기 클라이언트 사용
- 페이지 본문은 storage format (HTML)으로 가져옴
- content_hash로 변경 감지하여 불필요한 재처리 방지
- CONFLUENCE_SPACES 환경 변수로 지정된 스페이스만 대상으로 동기화

#### 기술 스택

- httpx, Confluence REST API v2

#### 완료 테스트

- [ ] 테스트 스페이스의 페이지 목록 조회 성공
- [ ] 페이지 본문 HTML 정상 수신 확인

---

### T8. 문서 청킹 파이프라인

- **예상 시간**: 1시간
- **의존성**: T7 (Confluence 클라이언트)
- **병렬 가능**: 없음

#### 작업 계획

- Confluence HTML → 구조 인식 파서 구현
- 헤딩/테이블/코드 블록 기반 의미 단위 분할
- 상위 헤딩 컨텍스트를 하위 청크 메타데이터에 포함
- 청크 크기 제어 (512~1024 토큰)

#### 생성 파일

- `backend/app/rag/chunker.py` — HTML 파서 + 청킹 로직
- `backend/app/rag/models.py` — Chunk 데이터 모델

#### 핵심 설계 결정

- BeautifulSoup4로 HTML 파싱
- LangChain RecursiveCharacterTextSplitter를 보조로 사용 (청크 크기 초과 시)
- 각 청크에 breadcrumb 메타데이터 포함 (페이지 제목 > h1 > h2 > ...)

#### 기술 스택

- BeautifulSoup4, LangChain TextSplitter, tiktoken

#### 완료 테스트

- [ ] 샘플 Confluence HTML에서 청크 생성 확인
- [ ] 메타데이터(계층 정보, 페이지 URL) 포함 확인
- [ ] 청크 크기가 512~1024 토큰 범위 내인지 확인

---

### T9. APScheduler 동기화 스케줄러

- **예상 시간**: 20분
- **의존성**: T7, T8
- **병렬 가능**: 없음

#### 작업 계획

- APScheduler 설정 (주기적 동기화 잡)
- 수동 트리거 기능
- 동기화 상태 관리 (시작/완료/실패 기록)

#### 생성 파일

- `backend/app/sync/scheduler.py` — 스케줄러 설정 및 잡 정의

#### 핵심 설계 결정

- AsyncIOScheduler 사용
- 기본 주기: 6시간
- 동기화 이력을 PostgreSQL에 기록
- 백그라운드 비동기 처리: API 요청을 블로킹하지 않음
- 증분 처리: 페이지 단위로 처리하며, 각 페이지 완료 시 상태를 DB에 기록. 중단 시 미처리 페이지부터 재개

#### 기술 스택

- APScheduler 3.x (AsyncIOScheduler)

#### 완료 테스트

- [ ] 스케줄러 시작/중지 확인
- [ ] 수동 트리거로 동기화 실행 확인

---

## Phase 4: RAG 파이프라인

### T10. 임베딩 파이프라인

- **예상 시간**: 30분
- **의존성**: T5 (ChromaDB), T8 (청킹)
- **병렬 가능**: T11과 병렬

#### 작업 계획

- 청크를 OpenAI Embeddings API로 벡터화
- ChromaDB에 벡터 + 메타데이터 저장
- 배치 처리 (한 번에 최대 100개 청크)

#### 생성 파일

- `backend/app/rag/embedder.py` — 임베딩 생성 + ChromaDB 저장

#### 핵심 설계 결정

- text-embedding-3-small 모델 사용 (1536 차원)
- 이미 임베딩된 청크는 content_hash로 스킵

#### 기술 스택

- OpenAI API (embeddings), chromadb

#### 완료 테스트

- [ ] 샘플 청크 임베딩 → ChromaDB 저장 확인
- [ ] 유사도 검색으로 관련 청크 반환 확인

---

### T11. 그래프 구축 파이프라인

- **예상 시간**: 40분
- **의존성**: T6 (Neo4j), T8 (청킹)
- **병렬 가능**: T10과 병렬

#### 작업 계획

- 청크/페이지 데이터로 Neo4j 노드 생성
- 페이지 간 링크, 부모-자식, 라벨 관계 엣지 생성
- Confluence 페이지 HTML에서 내부 링크 파싱

#### 생성 파일

- `backend/app/rag/graph_builder.py` — 그래프 노드/엣지 생성

#### 핵심 설계 결정

- MERGE 쿼리로 중복 노드 방지
- 링크 파싱은 `<a>` 태그의 href에서 Confluence 페이지 ID 추출

#### 기술 스택

- neo4j (Python driver), BeautifulSoup4

#### 완료 테스트

- [ ] 샘플 데이터로 노드/엣지 생성 확인
- [ ] 그래프 탐색 쿼리로 연관 페이지 조회 확인

---

### T12. 벡터 검색 모듈

- **예상 시간**: 20분
- **의존성**: T10 (임베딩)
- **병렬 가능**: T13과 병렬

#### 작업 계획

- 질문을 임베딩하여 ChromaDB에서 유사 청크 검색
- top-k 결과 반환 (기본 k=5)
- 메타데이터 필터링 (스페이스, 라벨)

#### 생성 파일

- `backend/app/rag/vector_search.py` — 벡터 유사도 검색

#### 핵심 설계 결정

- 코사인 유사도 사용
- 최소 유사도 임계값 설정으로 노이즈 필터링

#### 기술 스택

- OpenAI API (embeddings), chromadb

#### 완료 테스트

- [ ] 테스트 질문으로 관련 청크 top-5 반환 확인
- [ ] 유사도 점수가 포함된 결과 확인

---

### T13. 그래프 검색 모듈

- **예상 시간**: 30분
- **의존성**: T11 (그래프 구축)
- **병렬 가능**: T12와 병렬

#### 작업 계획

- 벡터 검색 결과의 페이지를 기점으로 이웃 노드 탐색
- N-hop 관계 탐색 (기본 2-hop)
- 관련 페이지/청크 수집

#### 생성 파일

- `backend/app/rag/graph_search.py` — 그래프 탐색 검색

#### 핵심 설계 결정

- 벡터 검색 결과를 시드로 그래프 탐색 (하이브리드 검색)
- 탐색 깊이, 관계 유형별 가중치 설정 가능

#### 기술 스택

- neo4j (Cypher 쿼리)

#### 완료 테스트

- [ ] 시드 페이지에서 연관 페이지 탐색 확인
- [ ] 하이브리드 검색(벡터 + 그래프) 결합 결과 확인

---

### T14. AgentRAG 오케스트레이션

- **예상 시간**: 1시간 30분
- **의존성**: T12 (벡터 검색), T13 (그래프 검색)
- **병렬 가능**: 없음

#### 작업 계획

- LangGraph로 에이전트 그래프 구성
- 질문 분석 에이전트 (gpt-5-mini): 질문 분류 + 검색 전략 결정
- 검색 에이전트 (gpt-5-mini): 벡터/그래프 검색 수행
- 답변 생성 에이전트 (gpt-5.2): 컨텍스트 기반 답변 + 출처 생성
- 검증 에이전트 (gpt-5-mini): 답변-출처 일치 검증

#### 생성 파일

- `backend/app/rag/agents/analyzer.py` — 질문 분석 에이전트
- `backend/app/rag/agents/retriever.py` — 검색 에이전트
- `backend/app/rag/agents/generator.py` — 답변 생성 에이전트
- `backend/app/rag/agents/verifier.py` — 검증 에이전트
- `backend/app/rag/pipeline.py` — LangGraph 파이프라인 정의

#### 핵심 설계 결정

- LangGraph StateGraph 사용
- 각 에이전트는 독립 노드, 상태 객체로 데이터 전달
- 검증 실패 시 답변 재생성 (최대 1회 재시도)

#### 기술 스택

- LangGraph, OpenAI API (gpt-5.2, gpt-5-mini)

#### 완료 테스트

- [ ] 단순 질문 → 벡터 검색만으로 답변 생성 확인
- [ ] 복잡한 질문 → 하이브리드 검색 + 다단계 추론 확인
- [ ] 검증 에이전트가 환각 답변을 탐지하는지 확인

---

## Phase 5: API & UI

### T15. Backend API 엔드포인트

- **예상 시간**: 40분
- **의존성**: T14 (AgentRAG)
- **병렬 가능**: T16과 병렬

#### 작업 계획

- `POST /api/ask` — 질문 수신 → RAG 파이프라인 호출 → 답변 반환
- `POST /api/sync` — 수동 동기화 트리거
- `GET /api/sync/status` — 동기화 상태 조회
- 스트리밍 응답 지원 (SSE)

#### 생성 파일

- `backend/app/api/ask.py` — 질문 답변 라우터
- `backend/app/api/sync.py` — 동기화 라우터
- `backend/app/api/schemas.py` — 요청/응답 스키마

#### 핵심 설계 결정

- SSE(Server-Sent Events)로 답변 스트리밍
- 요청/응답 Pydantic 스키마로 검증

#### 기술 스택

- FastAPI, Pydantic, SSE (sse-starlette)

#### 완료 테스트

- [ ] `/api/ask`에 질문 전송 → 답변 + 출처 반환 확인
- [ ] `/api/sync` 수동 트리거 동작 확인
- [ ] Swagger UI에서 전체 API 테스트

---

### T16. Frontend UI

- **예상 시간**: 1시간
- **의존성**: T3 (Frontend 스캐폴드)
- **병렬 가능**: T15와 병렬

#### 작업 계획

- 질문 입력 폼 (textarea + 전송 버튼)
- 답변 표시 영역 (마크다운 렌더링)
- 출처 링크 목록 (컨플루언스 페이지 링크 + 발췌)
- 로딩 상태, 에러 처리
- 스트리밍 답변 표시

#### 생성 파일

- `frontend/src/app/page.tsx` — 메인 질문/답변 페이지 (수정)
- `frontend/src/components/QuestionForm.tsx` — 질문 입력 컴포넌트
- `frontend/src/components/AnswerDisplay.tsx` — 답변 표시 컴포넌트
- `frontend/src/components/SourceList.tsx` — 출처 목록 컴포넌트

#### 핵심 설계 결정

- Client Component로 질문 폼/답변 영역 구현 (상태 관리 필요)
- SSE로 스트리밍 답변 수신
- react-markdown으로 답변 렌더링

#### 기술 스택

- Next.js (App Router), React, Tailwind CSS, react-markdown

#### 완료 테스트

- [ ] 질문 입력 → 전송 → 로딩 상태 표시 확인
- [ ] 답변 마크다운 렌더링 확인
- [ ] 출처 링크 클릭 시 컨플루언스 페이지 이동 확인

---

### T17. Frontend-Backend 연동

- **예상 시간**: 30분
- **의존성**: T15 (Backend API), T16 (Frontend UI)
- **병렬 가능**: 없음

#### 작업 계획

- API 클라이언트 모듈 작성
- SSE 스트리밍 연결
- 에러 핸들링 (네트워크 오류, 타임아웃)
- 환경별 API URL 설정

#### 생성 파일

- `frontend/src/lib/api.ts` — API 클라이언트

#### 핵심 설계 결정

- fetch API + EventSource로 SSE 처리
- 환경 변수로 API URL 관리 (NEXT_PUBLIC_API_URL)

#### 기술 스택

- Fetch API, EventSource

#### 완료 테스트

- [ ] 브라우저에서 질문 → Backend → 스트리밍 답변 수신 확인
- [ ] 네트워크 오류 시 에러 메시지 표시 확인

---

## Phase 6: 품질 보증

### T18. 로깅 및 모니터링

- **예상 시간**: 30분
- **의존성**: T17 (연동 완료)
- **병렬 가능**: T19와 병렬

#### 작업 계획

- 구조화 로깅 설정 (structlog 또는 python-json-logger)
- 요청별 trace ID 부여
- RAG 파이프라인 단계별 로그 (검색 결과 수, 응답 시간, 모델 호출 등)
- 에러 추적 및 알림 기반 마련

#### 생성 파일

- `backend/app/core/logging.py` — 로깅 설정

#### 핵심 설계 결정

- JSON 형태의 구조화 로그 출력
- 요청 ID(trace_id)로 전체 파이프라인 추적 가능

#### 기술 스택

- structlog, Python logging

#### 완료 테스트

- [ ] API 요청 시 구조화 로그 출력 확인
- [ ] trace_id로 요청 흐름 추적 가능 확인

---

### T19. 단위 테스트

- **예상 시간**: 1시간
- **의존성**: T17 (연동 완료)
- **병렬 가능**: T18과 병렬

#### 작업 계획

- pytest 설정 및 테스트 디렉토리 구조 생성
- 주요 모듈별 단위 테스트 작성:
  - 청킹 파이프라인 (HTML 파싱, 청크 크기 검증)
  - 벡터 검색 (mock 임베딩으로 검색 결과 검증)
  - 그래프 검색 (mock Neo4j로 탐색 결과 검증)
  - AgentRAG 파이프라인 (mock LLM으로 흐름 검증)
  - API 엔드포인트 (FastAPI TestClient)

#### 생성 파일

- `backend/tests/conftest.py` — pytest 픽스처
- `backend/tests/test_chunker.py`
- `backend/tests/test_vector_search.py`
- `backend/tests/test_graph_search.py`
- `backend/tests/test_pipeline.py`
- `backend/tests/test_api.py`
- `backend/pytest.ini`

#### 핵심 설계 결정

- 외부 서비스(OpenAI, Confluence)는 mock 처리
- FastAPI TestClient로 API 통합 테스트
- 테스트 커버리지 목표: 주요 비즈니스 로직 80% 이상

#### 기술 스택

- pytest, pytest-asyncio, httpx (TestClient)

#### 완료 테스트

- [ ] `pytest` 실행 시 전체 테스트 통과
- [ ] 주요 모듈 커버리지 80% 이상

---

### T20. End-to-End 테스트

- **예상 시간**: 1시간
- **의존성**: T18, T19
- **병렬 가능**: 없음

#### 작업 계획

- Playwright로 브라우저 E2E 테스트 작성
- 실제 Confluence 문서로 전체 파이프라인 테스트
- 동기화 → 청킹 → 임베딩 → 질문 → 답변 흐름 검증
- 다양한 질문 유형 테스트 (단순 사실, 복합 질문, 존재하지 않는 정보)

#### 생성 파일

- `frontend/e2e/ask.spec.ts` — 질문/답변 E2E 테스트
- `frontend/playwright.config.ts`

#### 기술 스택

- Playwright

#### 완료 테스트

- [ ] Confluence 동기화 정상 완료
- [ ] 질문에 대해 정확한 답변 + 올바른 출처 반환
- [ ] 존재하지 않는 정보 질문 시 적절한 응답
- [ ] Playwright 테스트 자동 실행 통과

---

### T21. Docker Compose 전체 구동 테스트

- **예상 시간**: 30분
- **의존성**: T20 (E2E 테스트)
- **병렬 가능**: 없음

#### 작업 계획

- `docker compose up`으로 전체 서비스 기동
- 초기 마이그레이션 자동 실행 확인
- 브라우저에서 전체 기능 동작 확인

#### 완료 테스트

- [ ] 5개 서비스 정상 기동 확인
- [ ] 브라우저에서 질문 → 답변 흐름 동작
- [ ] 컨테이너 재시작 후 데이터 영속성 확인

---

## 요약

| Phase | 태스크 | 병렬 가능 | 예상 시간 (병렬 기준) |
|-------|--------|-----------|----------------------|
| 0. 환경 설정 | T0 | - | 15분 |
| 1. 부트스트랩 | T1, T2, T3 | 모두 병렬 | 30분 |
| 2. 데이터 레이어 | T4, T5, T6 | 모두 병렬 | 30분 |
| 3. Confluence 연동 | T7, T8, T9 | 순차 | 2시간 |
| 4. RAG 파이프라인 | T10~T14 | T10∥T11, T12∥T13 | 2시간 40분 |
| 5. API & UI | T15, T16, T17 | T15∥T16 | 2시간 10분 |
| 6. 품질 보증 | T18~T21 | T18∥T19 | 3시간 |
| **합계** | **22개 태스크** | | **약 11시간 25분** |

### 시간 산출 근거

- **Phase 4**: T10(30분)∥T11(40분) → 40분, T12(20분)∥T13(30분) → 30분, T14(1시간 30분) = 2시간 40분
- **Phase 6**: T18(30분)∥T19(1시간) → 1시간, T20(1시간), T21(30분) = 2시간 30분 + 여유 30분 = 3시간
