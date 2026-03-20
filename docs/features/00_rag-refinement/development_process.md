# RAG 정교화 — 개발 프로세스

## 태스크 의존성

```
[T1 models.py]──────────────────────┐
[T2 chunker.py]─────────────────────┤
[T6 run_sync.py]────────────────────┼──→ [T3 summarizer.py] ──┐
[T7 alembic migration]──────────────┘    [T4 embedder.py]  ───┼──→ [T5 scheduler.py] ──→ [배포]
                                                              ┘
```

- **그룹 A (병렬)**: T1, T2, T6, T7 — 상호 독립
- **그룹 B (병렬, A 완료 후)**: T3, T4 — T1·T2 완료 필요
- **그룹 C (순차, B 완료 후)**: T5 — T3·T4 완료 필요
- **배포**: T5 + T7 완료 후

---

## 태스크 목록

### 그룹 A — 독립 태스크 (병렬)

#### T1. `backend/app/rag/models.py` — ChunkWithContext 추가

**변경 내용**:
```python
@dataclass
class ChunkWithContext:
    """summarizer가 생성하는 컨텍스트가 붙은 청크."""
    chunk: Chunk
    subtitle: str        # 페이지 소제목
    context_summary: str # 청크 맥락 요약
    index_text: str      # subtitle + "\n" + context_summary (임베딩 입력용, ChromaDB 미저장)
```

**완료 테스트**:
- `from app.rag.models import ChunkWithContext` import 성공
- `ChunkWithContext(chunk=..., subtitle="x", context_summary="y", index_text="x\ny")` 인스턴스 생성 확인

---

#### T2. `backend/app/rag/chunker.py` — passthrough 로직 추가

**변경 내용**:
1. 상수 추가: `WHOLE_PAGE_TOKENS = 2048`
2. 헬퍼 추가: `extract_plain_text(html: str) -> str`
   - BeautifulSoup으로 HTML → 평문 추출 (get_text)
3. `chunk_confluence_html()` 상단에 passthrough 판단 추가:
   ```python
   full_text = extract_plain_text(html)
   if count_tokens(full_text) <= WHOLE_PAGE_TOKENS:
       return [_make_chunk(full_text, meta.title, meta, 0)]
   ```

**완료 테스트**:
- 짧은 HTML(< 2048 토큰) → 단일 청크 반환 확인
- 긴 HTML(> 2048 토큰) → 기존 헤딩 기반 청킹 동작 확인

---

#### T6. `scripts/run_sync.py` — `--force` 플래그 추가

**변경 내용**:
1. argparse에 `--force` 플래그 추가 (action="store_true")
2. `sync_space()` 호출 시 `force=args.force` 인자 전달
3. `scheduler.sync_space()`가 `force: bool = False` 파라미터를 받도록 시그니처 수정
   - `force=True`이면 content_hash 비교 건너뜀 (모든 페이지 재처리)

**완료 테스트**:
- `python run_sync.py --help`에 `--force` 옵션 표시 확인

---

#### T7. Alembic 마이그레이션 — `chunk_contexts` 테이블 추가

**변경 내용**:
새 마이그레이션 파일 `backend/alembic/versions/0002_add_chunk_contexts.py` 생성:

```python
"""add chunk_contexts table

Revision ID: 0002
Revises: 0001
"""
from alembic import op
import sqlalchemy as sa

revision = '0002'
down_revision = '0001'

def upgrade():
    op.create_table(
        'chunk_contexts',
        sa.Column('id', sa.Integer(), primary_key=True),
        sa.Column('chunk_id', sa.String(16), nullable=False),
        sa.Column('page_id', sa.String(64), nullable=False),
        sa.Column('content_hash', sa.String(64), nullable=False),
        sa.Column('subtitle', sa.Text(), nullable=False),
        sa.Column('context_summary', sa.Text(), nullable=False),
        sa.Column('created_at', sa.DateTime(timezone=True), server_default=sa.text('now()'), nullable=False),
        sa.UniqueConstraint('chunk_id', 'content_hash', name='uq_chunk_contexts_chunk_hash'),
    )
    op.create_index('ix_chunk_contexts_page_id', 'chunk_contexts', ['page_id'])
    op.create_index('ix_chunk_contexts_chunk_id', 'chunk_contexts', ['chunk_id'])

def downgrade():
    op.drop_index('ix_chunk_contexts_chunk_id', table_name='chunk_contexts')
    op.drop_index('ix_chunk_contexts_page_id', table_name='chunk_contexts')
    op.drop_table('chunk_contexts')
```

**완료 테스트**:
- `alembic upgrade head` 성공
- DB에 `chunk_contexts` 테이블 존재 확인

---

### 그룹 B — 그룹 A 완료 후 병렬 실행

#### T3. `backend/app/rag/summarizer.py` — 신규 파일

**구현 내용**:
- `_SUMMARIZE_MODEL = "gpt-5-mini"`
- `_SUMMARIZE_CONCURRENCY = 10` (asyncio.Semaphore)
- `_generate_subtitle(client, page_title, page_text) -> str`: 페이지 소제목 생성 (LLM)
- `_generate_chunk_summary(client, page_title, subtitle, breadcrumb, chunk_content) -> str`: 청크 맥락 요약 생성 (LLM)
- `generate_context(chunks, page_text, page_title, content_hash, db_session) -> list[ChunkWithContext]`:
  - chunk_contexts 테이블 캐시 조회 (chunk_id + content_hash)
  - 캐시 미스 시 LLM 호출 (Semaphore 병렬)
  - 결과를 chunk_contexts 테이블에 저장
  - ChunkWithContext 리스트 반환

**프롬프트**:
- subtitle: 설계 문서 `## LLM 프롬프트 설계` 참고
- context_summary: 설계 문서 `## LLM 프롬프트 설계` 참고

**완료 테스트**:
- `from app.rag.summarizer import generate_context` import 성공
- 함수 시그니처 `generate_context(chunks, page_text, page_title, content_hash, db_session)` 확인

---

#### T4. `backend/app/rag/embedder.py` — 요약 임베딩으로 수정

**변경 내용**:
1. `embed_chunks(chunks: list[Chunk])` → `embed_chunks(chunks_with_ctx: list[ChunkWithContext])`로 시그니처 변경
2. `_embed_single()`: `chunk.content` → `cwc.index_text` 임베딩
3. `_build_metadata()`: `ChunkWithContext`를 받아 `subtitle`, `context_summary` 필드 추가
4. ChromaDB upsert: `documents=[cwc.chunk.content ...]` (원본 유지)
5. `embed_query()` 함수는 변경 없음

**완료 테스트**:
- `from app.rag.embedder import embed_chunks` import 성공
- 함수 시그니처 변경 확인

---

### 그룹 C — 순차 (그룹 B 완료 후)

#### T5. `backend/app/sync/scheduler.py` — summarizer 단계 추가

**변경 내용**:
1. `sync_space()` 시그니처에 `force: bool = False` 파라미터 추가
2. `force=True`이면 content_hash 비교 건너뜀 (모든 페이지 재처리)
3. chunking 후 summarizer 단계 삽입:
   ```python
   page_text = extract_plain_text(page.body)  # chunker 헬퍼 재사용
   chunks_with_ctx = await generate_context(chunks, page_text, page.title, page.content_hash, db)
   await embed_chunks(chunks_with_ctx)
   ```
4. 기존 `embed_chunks(chunks)` 호출 → `embed_chunks(chunks_with_ctx)` 로 교체

**완료 테스트**:
- 단일 페이지 동기화 로그에 "Generating context for N chunks" 로그 확인

---

## 배포 절차

### 1. 버전 범프

`backend/app/version.py`: `1.0.6` → `1.1.0`

(MINOR 변경: Contextual Chunk Indexing 기능 추가)

### 2. 컨테이너 배포

```bash
# 변경된 파일 복사
MSYS_NO_PATHCONV=1 docker cp backend/app/rag/models.py ai-ragbase-answer-backend-1:/app/app/rag/models.py
MSYS_NO_PATHCONV=1 docker cp backend/app/rag/chunker.py ai-ragbase-answer-backend-1:/app/app/rag/chunker.py
MSYS_NO_PATHCONV=1 docker cp backend/app/rag/summarizer.py ai-ragbase-answer-backend-1:/app/app/rag/summarizer.py
MSYS_NO_PATHCONV=1 docker cp backend/app/rag/embedder.py ai-ragbase-answer-backend-1:/app/app/rag/embedder.py
MSYS_NO_PATHCONV=1 docker cp backend/app/sync/scheduler.py ai-ragbase-answer-backend-1:/app/app/sync/scheduler.py
MSYS_NO_PATHCONV=1 docker cp backend/alembic/versions/0002_add_chunk_contexts.py ai-ragbase-answer-backend-1:/app/alembic/versions/0002_add_chunk_contexts.py
MSYS_NO_PATHCONV=1 docker cp scripts/run_sync.py ai-ragbase-answer-backend-1:/app/scripts/run_sync.py
MSYS_NO_PATHCONV=1 docker cp backend/app/version.py ai-ragbase-answer-backend-1:/app/app/version.py

# pycache 제거
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c "find /app -name '*.pyc' -delete; find /app -name '__pycache__' -type d -exec rm -rf {} + 2>/dev/null; echo 'done'"
```

### 3. DB 마이그레이션

```bash
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c "cd /app && alembic upgrade head"
```

### 4. ChromaDB 초기화

```bash
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 python3 -c "
import chromadb
client = chromadb.HttpClient(host='chromadb', port=8000)
client.delete_collection('confluence_chunks')
client.create_collection('confluence_chunks')
print('ChromaDB collection reset')
"
```

### 5. 전체 재동기화

```bash
MSYS_NO_PATHCONV=1 docker exec -d ai-ragbase-answer-backend-1 bash -c \
  "python -u /app/scripts/run_sync.py --force > /app/logs/sync.log 2>&1"
```

---

## 품질 검증 (재동기화 전후)

### 검증 절차

재동기화 **전** (현재 상태)에 아래 질문들로 검색 결과를 기록하고,
재동기화 **후**에 동일 질문으로 top-5 결과를 비교한다.

```bash
# 검색 API 테스트
curl -X POST http://localhost:8000/api/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "...질문...", "search_strategy": "simple"}'
```

### 검증 질문 셋 (최소 10개)

개발 완료 후 사전에 수집한 실제 Confluence 내용 기반으로 확정한다.
기준: 현재 검색이 잘 안 되는 질문 위주로 선정.

| # | 질문 | 재동기화 전 top-1 | 재동기화 후 top-1 | 개선 여부 |
|---|------|-----------------|-----------------|---------|
| 1 | (검증 시 작성) | | | |
| ... | | | | |

### 판정 기준

- **성공**: 10개 중 7개 이상 질문에서 관련 문서가 top-5 내에 포함
- **실패**: 6개 이하일 경우 → 설계 문서의 "검색 품질 검증" 섹션 참고하여 HyDE 등 보완 방안 검토

---

## 진행 상황

- [ ] T1. models.py — ChunkWithContext 추가
- [ ] T2. chunker.py — passthrough 로직 추가
- [ ] T6. run_sync.py — --force 플래그 추가
- [ ] T7. alembic migration — chunk_contexts 테이블
- [ ] T3. summarizer.py 신규 생성
- [ ] T4. embedder.py — 요약 임베딩으로 수정
- [ ] T5. scheduler.py — summarizer 단계 삽입
- [ ] 버전 범프 (1.0.6 → 1.1.0)
- [ ] 컨테이너 배포
- [ ] DB 마이그레이션
- [ ] ChromaDB 초기화
- [ ] 전체 재동기화
- [ ] 품질 검증
