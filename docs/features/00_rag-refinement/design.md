# RAG 정교화 — 설계 문서

## 시스템 아키텍처

### 변경 전후 비교

```
[현재]
Confluence HTML → chunker → embedder(원본 임베딩) → ChromaDB(원본 벡터+원본 문서)

[변경 후]
Confluence HTML → chunker(+passthrough) → summarizer → embedder(요약 임베딩) → ChromaDB(요약 벡터+원본 문서)
                                                ↕ 캐시 (PostgreSQL chunk_contexts)
```

### 전체 동기화 파이프라인

```
scheduler.sync_space()
  │
  ├─ ConfluenceClient: 페이지 스텁 + 본문 병렬 페치
  │
  ├─ 변경 감지 (content_hash)
  │     변경 없음 → 건너뜀 (요약 재사용)
  │     변경/신규 → 아래 단계 진행
  │
  ├─ chunker.chunk_confluence_html()
  │     총 토큰 ≤ 2048 → 단일 청크 (passthrough)
  │     총 토큰 > 2048 → 기존 헤딩 기반 청킹
  │
  ├─ summarizer.generate_context()  ← 신규
  │     페이지 subtitle 생성 (gpt-5-mini, 1회/페이지)
  │     각 청크 context_summary 생성 (gpt-5-mini, 1회/청크)
  │     PostgreSQL chunk_contexts 테이블에 저장 (캐시)
  │
  ├─ embedder.embed_chunks()
  │     embed(subtitle + "\n" + context_summary) → ChromaDB vector
  │     document = 원본 chunk.content
  │     metadata = {page_id, title, url, breadcrumb, subtitle, context_summary, ...}
  │
  └─ graph_builder.build_graph() (변경 없음)
```

### 검색 흐름 (변경 없음)

```
질문 → embed(question) → ChromaDB 코사인 유사도 검색
  → 매칭 청크의 document(원본) 반환
  → Retriever → Generator → Verifier
```

---

## 기술 스택

| 구성 요소 | 기술 | 비고 |
|-----------|------|------|
| 요약 생성 | OpenAI-compatible API (gpt-5-mini) | LiteLLM 프록시 경유 |
| 벡터 임베딩 | text-embedding-3-small | 변경 없음 |
| 벡터 DB | ChromaDB | 스키마 확장 (metadata 필드 추가) |
| 관계형 DB | PostgreSQL | `chunk_contexts` 테이블 추가 |
| 비동기 처리 | asyncio.Semaphore(10) | summarizer도 동일 패턴 적용 |

---

## 데이터 모델

### PostgreSQL: `chunk_contexts` 테이블 (신규)

```sql
CREATE TABLE chunk_contexts (
    id              SERIAL PRIMARY KEY,
    chunk_id        VARCHAR(16)  NOT NULL,
    page_id         VARCHAR(64)  NOT NULL,
    content_hash    VARCHAR(64)  NOT NULL,  -- 이 요약이 생성된 시점의 페이지 해시
    subtitle        TEXT         NOT NULL,  -- 페이지 소제목
    context_summary TEXT         NOT NULL,  -- 청크 맥락 요약
    created_at      TIMESTAMPTZ  NOT NULL DEFAULT now(),
    UNIQUE (chunk_id, content_hash)
);
CREATE INDEX ix_chunk_contexts_page_id ON chunk_contexts(page_id);
CREATE INDEX ix_chunk_contexts_chunk_id ON chunk_contexts(chunk_id);
```

**캐시 전략**: `chunk_id + content_hash` 조합이 존재하면 LLM 호출 없이 재사용.
페이지 내용이 바뀌면 `content_hash`가 달라지므로 자동으로 새 요약 생성.

> **의도된 동작**: 페이지 내용이 변경되면 `_make_chunk_id()`가 새 chunk_id를 생성하므로 캐시 히트가 없다. 변경된 페이지는 항상 새 요약이 생성되며, 이는 설계 의도다.

### ChromaDB `confluence_chunks` 컬렉션 — metadata 필드 추가

| 필드 | 기존 | 변경 |
|------|------|------|
| `page_id` | ✅ | 유지 |
| `space_key` | ✅ | 유지 |
| `title` | ✅ | 유지 |
| `url` | ✅ | 유지 |
| `breadcrumb` | ✅ | 유지 |
| `author` | ✅ | 유지 |
| `labels` | ✅ | 유지 |
| `subtitle` | ❌ | **추가**: 페이지 소제목 |
| `context_summary` | ❌ | **추가**: 청크 맥락 요약 |

> `document` 필드: 기존과 동일하게 원본 청크 텍스트 저장
>
> `index_text`(`subtitle + "\n" + context_summary`)는 Python 데이터 클래스(`ChunkWithContext`)에만 존재하며 ChromaDB metadata에는 저장하지 않는다. 필요 시 `subtitle + "\n" + context_summary`로 재구성 가능하므로 중복 저장을 피한다.

---

## 모듈 설계

### 신규: `backend/app/rag/summarizer.py`

```python
# 핵심 인터페이스

async def generate_context(
    chunks: list[Chunk],
    page_text: str,       # 페이지 평문 텍스트 (HTML 아님). subtitle 생성 시 최대 2,000자 사용.
                          # context_summary 생성에는 사용되지 않음 (subtitle + breadcrumb로 충분).
                          # 호출부(scheduler)에서 HTML → 평문 변환 후 전달.
    page_title: str,
    content_hash: str,
    db_session: AsyncSession,
) -> list[ChunkWithContext]:
    """
    청크 리스트에 대해 subtitle + context_summary를 생성한다.

    - chunk_contexts 테이블에 캐시가 있으면 재사용 (LLM 호출 없음)
    - 없으면 LLM(gpt-5-mini)으로 생성 후 저장
    - Semaphore(10)으로 병렬 처리
    """

# 반환 타입
@dataclass
class ChunkWithContext:
    chunk: Chunk
    subtitle: str        # 페이지 소제목
    context_summary: str # 청크 맥락 요약
    index_text: str      # subtitle + "\n" + context_summary (임베딩 입력용, ChromaDB 미저장)
```

### LLM 프롬프트 설계

**페이지 소제목 생성** (1회/페이지):

```
system: 당신은 기술 문서를 분석하는 전문가입니다.

user: 다음 Confluence 페이지의 핵심을 한 문장(소제목)으로 요약해주세요.
소제목은 검색 시 이 페이지를 찾는 데 도움이 되도록 주요 키워드를 포함해야 합니다.

제목: {page_title}
내용(최대 2000자): {truncated_content}

소제목만 출력하세요.
```

**청크 맥락 요약 생성** (1회/청크):

```
system: 당신은 기술 문서를 분석하는 전문가입니다.

user: 다음은 Confluence 페이지 '{page_title}'의 일부입니다.
이 섹션이 전체 페이지에서 어떤 맥락인지, 어떤 핵심 내용을 담고 있는지 2~3문장으로 요약해주세요.
요약은 이 섹션만 읽지 않은 사람도 검색으로 찾을 수 있도록 충분한 맥락을 담아야 합니다.

[페이지 소제목]
{subtitle}

[현재 섹션 (breadcrumb: {breadcrumb})]
{chunk_content}

요약만 출력하세요.
```

> 청크 맥락 생성 시 페이지 전체 HTML 대신 소제목 + breadcrumb를 맥락으로 활용한다.
> 이유: 페이지 전체 전달 시 토큰 비용 급증. 소제목으로 충분한 맥락 제공 가능.

### 수정: `backend/app/rag/chunker.py`

```python
WHOLE_PAGE_TOKENS = 2048  # 이하이면 분할 없이 단일 청크 반환

def chunk_confluence_html(html: str, meta: PageMetadata) -> list[Chunk]:
    # 페이지 전체 토큰 수 계산
    full_text = extract_plain_text(html)  # 신규 헬퍼
    if count_tokens(full_text) <= WHOLE_PAGE_TOKENS:
        # passthrough: 단일 청크
        return [_make_chunk(full_text, meta.title, meta, 0)]

    # 기존 헤딩 기반 청킹 로직...
```

### 수정: `backend/app/rag/embedder.py`

```python
# 임베딩 대상 변경: content → index_text
async def _embed_single(client, chunk_with_ctx: ChunkWithContext, semaphore):
    async with semaphore:
        response = await client.embeddings.create(
            model=_EMBEDDING_MODEL,
            input=chunk_with_ctx.index_text,  # 요약 텍스트 임베딩
        )
        return chunk_with_ctx, response.data[0].embedding

def _build_metadata(cwc: ChunkWithContext) -> dict:
    return {
        **기존_메타데이터(cwc.chunk),
        "subtitle": cwc.subtitle,
        "context_summary": cwc.context_summary,
        # index_text는 ChromaDB에 저장하지 않음 (subtitle + context_summary로 재구성 가능)
    }

# ChromaDB upsert: document는 원본 유지
collection.upsert(
    documents=[cwc.chunk.content for cwc in batch],  # 원본 청크
    embeddings=[emb for _, emb in batch],             # 요약 임베딩
    ...
)
```

### 수정: `backend/app/sync/scheduler.py`

```python
# sync_space() 내 파이프라인에 summarizer 단계 추가
chunks = chunk_confluence_html(page.body, meta)
page_text = extract_plain_text(page.body)  # HTML → 평문 변환 (chunker의 헬퍼 재사용)
chunks_with_ctx = await generate_context(chunks, page_text, page.title, page.content_hash, db)
await embed_chunks_with_context(chunks_with_ctx)
```

---

## 전체 재동기화 전략

### 재동기화 필요 이유

기존 ChromaDB에는 원본 텍스트가 임베딩되어 있어 새 방식(요약 임베딩)과 혼재할 수 없다.
ChromaDB를 초기화하고 전체 재동기화가 필요하다.

### 절차

```bash
# 1. ChromaDB 컬렉션 초기화 (Neo4j, PostgreSQL은 유지)
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 python3 -c "
import chromadb
client = chromadb.HttpClient(host='chromadb', port=8000)
client.delete_collection('confluence_chunks')
client.create_collection('confluence_chunks')
print('ChromaDB collection reset')
"

# 2. DB 마이그레이션 (chunk_contexts 테이블 추가)
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c "cd /app && alembic upgrade head"

# 3. 전체 재동기화 실행 (--force: content_hash 동일해도 재처리)
MSYS_NO_PATHCONV=1 docker exec -d ai-ragbase-answer-backend-1 bash -c \
  "python -u /app/scripts/run_sync.py --force > /app/logs/sync.log 2>&1"
```

### 재동기화 비용 추정

passthrough(≤2048 토큰) 적용 시 전체 페이지의 97.3%가 단일 청크로 저장되므로,
현재 22,000개 청크는 재동기화 후 약 10,000~12,000개로 감소할 것으로 추정된다.

| 항목 | 수치 |
|------|------|
| passthrough 적용 후 예상 청크 수 | ~10,000~12,000개 (현행 22,000개 → 약 50% 감소) |
| LLM 호출 수 (첫 실행) | ~10,000~12,000회 (gpt-5-mini) |
| 예상 소요 시간 | Semaphore(10) 병렬, 청크당 ~1~2초 → 약 15~30분 |
| 이후 재동기화 | 변경 페이지만, 캐시 재활용 → 수 분 이내 |

> 추정 근거: 샘플 2,000청크 기준 868 고유 페이지 → 전체 ~9,650 페이지 추정.
> 97.3% passthrough(1청크) + 2.7% 멀티청크(평균 ~9청크) ≈ 9,390 + 2,340 ≈ 11,730청크.

---

## 디렉토리 구조 변경

```
backend/app/rag/
  chunker.py         # 수정: WHOLE_PAGE_TOKENS = 2048 추가, extract_plain_text() 헬퍼 추가
  summarizer.py      # 신규: subtitle + context_summary 생성
  embedder.py        # 수정: index_text 임베딩, 원본 document 유지
  models.py          # 수정: ChunkWithContext 데이터클래스 추가
  ...

backend/alembic/versions/
  xxxx_add_chunk_contexts.py  # 신규: chunk_contexts 테이블 마이그레이션

scripts/
  run_sync.py        # 수정: --force 플래그 추가
```

### `--force` 플래그 동작 명세

| 단계 | 일반 실행 | `--force` 실행 |
|------|-----------|----------------|
| content_hash 비교 | 동일하면 페이지 건너뜀 | **건너뜀 없이 모든 페이지 재처리** |
| chunk_contexts 캐시 조회 | content_hash 일치 시 재사용 | content_hash 일치 시 **동일하게 재사용** (LLM 호출 없음) |
| ChromaDB 임베딩 | chunk_id 존재 시 스킵 | ChromaDB 초기화 후 실행하므로 전체 재임베딩 |

**핵심**: `--force`는 content_hash 비교만 건너뛴다. 요약 캐시(chunk_contexts)는 content_hash가 동일하면 그대로 재활용하므로 내용이 바뀌지 않은 페이지는 LLM 호출이 발생하지 않는다.

---

## API 설계

이 피처는 기존 API(`POST /api/ask`)를 변경하지 않는다.
검색 결과로 반환되는 `document`는 여전히 원본 청크이며, `sources` 필드 구조도 동일하다.

---

## 알려진 제한사항 및 트레이드오프

| 항목 | 내용 |
|------|------|
| 요약 품질 | gpt-5-mini 사용으로 비용 절감. 요약이 부정확할 경우 검색 품질 저하 가능. 재동기화 전후 수동 검증 필요 (개발 프로세스 문서 참고) |
| 재동기화 시간 | passthrough 적용 후 첫 전체 재동기화 약 15~30분 소요 |
| ChromaDB 다운타임 | `delete_collection()` 후 재동기화 완료까지 `/api/ask` 벡터 검색 결과 0건. **운영 중 점검 시간대에 수행할 것** |
| passthrough 청크 크기 | passthrough 단일 청크는 최대 2,048 토큰까지 허용. Generator 컨텍스트 윈도우(수만 토큰)에 비해 충분한 여유가 있어 영향 없음 |
| ChromaDB 용량 | metadata 필드 2개 추가(`subtitle`, `context_summary`)로 약 10~15% 증가 |
| 쿼리 임베딩 | 질문은 그대로 임베딩 (요약-질문 임베딩 공간 불일치 가능성). 재동기화 전후 검색 품질 비교로 확인 필요 |
| Neo4j 미변경 | 그래프 검색은 기존과 동일하게 동작 |
