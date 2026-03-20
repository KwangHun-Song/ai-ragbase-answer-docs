# Confluence 동기화 최적화 방안

> 작성일: 2026-03-04
> 배경: DataAnalysis (1234페이지) 동기화에 26분+ 소요 → 병목 분석 및 개선안 도출

---

## 현재 파이프라인 구조 (순차)

```
sync_space(space_key)
  │
  ├─[1] get_spaces() → space 정보 조회
  │
  ├─[2] get_pages_in_space()
  │       ├─ _paginate("pages") → 가벼운 stub 목록 (✅ 이미 최적화됨)
  │       ├─ 제목 필터 + 하위 전파 (✅ 이미 구현됨)
  │       └─ asyncio.gather + Semaphore(10) body fetch (✅ 이미 최적화됨)
  │
  ├─[3] asyncio.gather + Semaphore(10) labels fetch (✅ 2026-03-04 최적화됨)
  │
  └─[4] 처리 루프 (❌ 순차 — 핵심 병목)
          for page in pages:
            ├─ SELECT WHERE page_id = ?   ← DB 쿼리 × N
            ├─ content_hash 비교
            ├─ PostgreSQL upsert + commit  ← 커밋 × N
            ├─ chunk_confluence_html()     ← CPU, 빠름
            ├─ embed_chunks()              ← API 호출 × N  ← 주요 병목
            └─ build_page_graph()          ← Neo4j 호출 × N
```

**1234페이지 기준 예상 소요 시간 (현재):**
| 단계 | 소요 시간 |
|------|----------|
| body + labels fetch | ~2분 (병렬) |
| 처리 루프 (DB+embed+graph) | ~24분 (순차) |
| **합계** | **~26분** |

---

## 최적화 안 A: 3단계 파이프라인 분리

### 개요
다운로드(Stage 1) → 변경 감지(Stage 2) → 배치 처리(Stage 3)으로 완전히 분리

```
[Stage 1] 병렬 다운로드 (현재 구현)
  asyncio.gather(body × 1234, labels × 1234, Semaphore=10)
          ↓ all_pages: list[ConfluencePageData]

[Stage 2] 배치 변경 감지
  SELECT WHERE page_id IN (1234개) → 1번 쿼리
  changed_pages = [p for p in all_pages if hash_changed(p)]

[Stage 3] 배치 처리
  ├─ bulk upsert PostgreSQL
  ├─ all_chunks = flatten([chunk_html(p) for p in changed_pages])
  ├─ embed_chunks_batch(all_chunks)   ← API 최소 호출
  └─ build_graph_batch(changed_pages) ← Neo4j multi-statement
```

### 예상 효과
- 1234페이지 기준: **~26분 → ~4-6분**
- DB 쿼리: N번 → 1번
- embed API: N번 → ceil(total_chunks / batch_size)번

### 예상 문제점

| 문제 | 설명 | 대응 방법 |
|------|------|----------|
| **메모리 폭발** | 1234페이지 body_html 전체를 메모리에 보유 (GB급 가능) | 스페이스당 최대 페이지 수 제한 또는 청크 단위 처리 |
| **크래시 복원력 저하** | Stage 3 도중 실패 시 Stage 1-2 재실행 필요 | Stage 2 완료 후 checkpoint 파일 저장 |
| **배치 임베딩 API 한도** | OpenAI: 최대 2048 tokens/item, 8192 items/batch | 청크를 2048개씩 분할하여 순차 배치 호출 |
| **Neo4j 배치 쓰기 복잡도** | 현재 build_page_graph()가 단일 page 처리 구조 | graph_builder.py 인터페이스 변경 필요 (큰 리팩터링) |
| **DB 트랜잭션 크기** | 1234개 upsert를 한 트랜잭션에 넣으면 DB 락 증가 | 100~200개씩 분할 커밋 |

---

## 최적화 안 B: 임시 파일 캐시

### 개요
병렬 다운로드 결과를 임시 JSON 파일로 저장 → 중단 후 재시작 시 재다운로드 없이 처리

```
/tmp/sync_{space_key}/
  ├─ page_12345.json  {"body_html": "...", "labels": [...], "hash": "...", "meta": {...}}
  ├─ page_12346.json
  └─ .completed       ← 다운로드 완료 마커

처리 단계에서 .json 읽어서 처리 → 완료 후 /tmp/sync_{space_key}/ 삭제
```

### 예상 효과
- 중단 재시작 시: 다운로드 단계 완전 스킵 (수십 분 절약)
- 메모리 사용량 감소: 전체 페이지를 메모리에 유지할 필요 없음

### 예상 문제점

| 문제 | 설명 | 대응 방법 |
|------|------|----------|
| **디스크 I/O 오버헤드** | 대용량 HTML body 파일 읽기/쓰기 | SSD 환경에서는 미미하나, HDD는 병목 가능 |
| **디스크 용량** | GlobalDev 6836페이지 × 평균 50KB = ~340MB | 처리 완료 페이지는 즉시 삭제, /tmp 용량 모니터링 |
| **파일 인코딩 문제** | 한글/특수문자 포함 HTML → JSON 직렬화 시 이스케이프 | UTF-8 명시, json.dumps(ensure_ascii=False) |
| **임시 파일 정리 실패** | 크래시 시 /tmp/sync_* 디렉터리가 남음 | 스타트업 시 오래된 임시 디렉터리 자동 삭제 로직 추가 |
| **동시 실행 충돌** | 두 sync 프로세스가 같은 space_key 처리 시 파일 충돌 | 파일명에 PID 또는 타임스탬프 포함 |

---

## 최적화 안 C: 배치 임베딩 (최우선 추천)

### 현황 파악
`embedder.py`의 `embed_chunks()`는 **이미 내부적으로 100청크 배치 처리**를 합니다:
```python
_BATCH_SIZE = 100
for batch_start in range(0, len(new_chunks), _BATCH_SIZE):
    response = await client.embeddings.create(...)  # 100개씩 API 호출
    collection.upsert(...)                           # 100개씩 ChromaDB upsert
```

### 실제 문제
페이지마다 `embed_chunks()`를 **개별 호출**하므로:
- `collection.get(ids=...)` (ChromaDB 존재 확인): N번
- OpenAI API 호출: 페이지당 평균 5청크 → 1번씩 → 총 N번
- `collection.upsert()`: N번

### 개요 (구현 매우 간단)
모든 페이지의 chunks를 먼저 수집 → `embed_chunks()` 1번 호출:

```python
# 현재 (페이지마다 개별 호출)
for page in changed_pages:
    chunks = chunk_html(page)
    await embed_chunks(chunks)     # ChromaDB check × N + API × N

# 개선 (scheduler.py만 수정, embedder.py 변경 없음)
page_chunks: dict[str, list[Chunk]] = {}
all_chunks: list[Chunk] = []
for page in changed_pages:
    chunks = chunk_html(page)
    page_chunks[page.page_id] = chunks
    all_chunks.extend(chunks)

# embed_chunks()는 내부에서 이미 100개씩 배치 처리
await embed_chunks(all_chunks)     # ChromaDB check × 1 + API × ceil(N/100)
```

### 예상 효과
- ChromaDB check: N번 → 1번
- OpenAI API 호출: N번 → ceil(total_chunks / 100)번
- ChromaDB upsert: N번 → ceil(total_chunks / 100)번
- 1234페이지 × 평균 5청크 = 6170청크 → API 호출 62번 (현재 1234번)
- 처리 시간: **~20분 → ~3-4분**

### 예상 문제점

| 문제 | 설명 | 대응 방법 |
|------|------|----------|
| **graph 빌드와 chunks 연결** | 현재 `build_page_graph(page, chunks)` 호출 시 해당 페이지의 chunks를 전달 | `page_chunks[page.page_id]` 딕셔너리로 페이지별 chunks 추적 |
| **부분 임베딩 실패** | 대량 배치 중 일부 실패 시 어떤 페이지가 영향받았는지 파악 어려움 | 실패 시 전체 스페이스 content_hash 초기화 후 재시도 |
| **메모리 사용 증가** | 스페이스 전체 chunks를 메모리에 보유 | 페이지 500개 단위로 미니배치 처리 |
| **DB 커밋과 embed 순서** | PostgreSQL upsert 완료 후 embed 실패 시 content_hash가 최신이지만 embed는 없음 | 현재도 동일 위험 존재, content_hash 초기화로 다음 동기화 시 재처리 |

---

## 최적화 안 D: PostgreSQL 배치 조회

### 개요
현재 각 페이지마다 `SELECT WHERE page_id = ?` → 한 번의 `IN` 쿼리로 전체 조회

```python
# 현재 (N번 쿼리)
for page in pages:
    existing = await session.execute(
        SELECT ConfluencePage WHERE page_id == page.page_id
    )

# 개선 (1번 쿼리)
all_ids = [p.page_id for p in pages]
results = await session.execute(
    SELECT ConfluencePage WHERE page_id IN (all_ids)
)
existing_map = {row.page_id: row for row in results.scalars()}

# 변경 감지
changed_pages = [p for p in pages
    if existing_map.get(p.page_id) is None
    or existing_map[p.page_id].content_hash != p.content_hash]
```

### 예상 효과
- DB 쿼리: N번 → 1번 (네트워크 왕복 N배 감소)
- 처리 시간: 쿼리 부분만 **~2분 → ~1초**

### 예상 문제점

| 문제 | 설명 | 대응 방법 |
|------|------|----------|
| **IN 절 크기 한도** | PostgreSQL은 IN(65535) 제한, 실용적으로 1만 이상 시 성능 저하 | 1000개씩 분할하여 IN 쿼리 |
| **upsert 처리 변경** | 기존 per-page commit → bulk upsert로 변경 필요 | SQLAlchemy `insert().on_conflict_do_update()` 사용 |
| **크래시 복원력 저하** | 배치 커밋 중 크래시 시 여러 페이지가 미저장 상태 | 100페이지씩 미니배치 커밋 유지 |
| **history 카운터 동기화** | `history.processed_pages` 업데이트 로직 변경 필요 | 배치 완료 후 일괄 업데이트 |

---

## 조합 추천안: C + D (빠른 효과, 낮은 리스크)

```
[현재]           페이지당: DB조회 + commit + chunk + embed API + graph = 순차
[C+D 적용 후]    전체:
  1. 1번 IN 쿼리 → changed_pages 추출           (1초)
  2. bulk chunk → all_chunks 생성               (CPU, 수초)
  3. embed_chunks_batch(all_chunks, size=512)    (API 배치, ~30초)
  4. 페이지별 graph 빌드 (병렬화 가능)           (~1-2분)
  5. bulk PostgreSQL upsert (100개 단위 커밋)    (~10초)
```

**예상 결과**: 1234페이지 기준 26분 → **3-4분**

---

## 장기 과제: 완전 비동기 스트리밍 파이프라인

```
Producer (다운로드)  →  Queue  →  Consumer (처리)
asyncio.gather        asyncio.Queue   embed + graph
  (병렬 fetch)         (buffer=100)    (병렬화 가능)
```

- 다운로드와 처리가 동시 진행 → 전체 지연 시간 추가 단축
- 구현 복잡도 높음 → 안 C+D 검증 후 적용 권장

---

## 구현 대상 파일

| 파일 | 변경 내용 |
|------|----------|
| `backend/app/sync/scheduler.py` | 처리 루프 → 배치 처리로 리팩터링 |
| `backend/app/rag/embedder.py` | `embed_chunks_batch()` 함수 추가 |
| `backend/app/rag/graph_builder.py` | `build_graph_batch()` 함수 추가 (선택) |
| `backend/app/sync/confluence_client.py` | 변경 없음 (이미 최적화됨) |
