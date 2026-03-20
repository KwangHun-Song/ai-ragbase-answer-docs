# Phase 4 코드 리뷰

## 리뷰 정보

- **리뷰 일시**: 2026-02-27
- **리뷰 대상 커밋**: `d2fe2fa` (T10+T11), `4ea6e95` (T12+T13)
- **리뷰 범위**: T10(임베딩 파이프라인), T11(그래프 구축), T12(벡터 검색), T13(그래프 검색)
- **변경 파일**: 4개 파일, +600줄

---

## 리뷰 결과 요약

| 심각도 | 건수 | 핵심 |
|--------|------|------|
| **Critical** | 0 | — |
| **High** | 3 | Neo4j 관계 타입 스키마 불일치, 그래프 트랜잭션 원자성 부재, chunk_id 재생성 이슈 |
| **Medium** | 4 | OpenAI 클라이언트 미캐싱, 설계 문서 Author 노드 누락, Chunk.page_id 인덱스 무용, 라벨 필터링 미구현 |
| **Low** | 3 | ChromaDB 대량 ID 조회, 외부 링크 오매칭 가능성, graph_search 관계별 가중치 미구현 |

---

## T10. 임베딩 파이프라인 (`embedder.py`, 121줄)

### High

#### H-3. `chunk_id` 기반 중복 검사의 잠재적 문제

- **파일**: `backend/app/rag/embedder.py:58-60`, `backend/app/rag/chunker.py:74-76`
- **내용**: `chunk_id = sha256(page_id:index:content[:200])`. 동일한 페이지 콘텐츠라도 앞에 섹션이 추가되면 기존 청크들의 `index`가 밀려 **모든 chunk_id가 변경**됨. ChromaDB에서 기존 벡터를 찾지 못해 동일 내용이 중복 저장될 수 있음.
- **영향**: 설계 문서의 "content_hash로 스킵" 의도와 불일치. 페이지 앞부분 수정 시 뒤쪽 미변경 청크도 모두 재임베딩됨 (비용 낭비). 또한 구 chunk_id 벡터가 ChromaDB에 잔류하여 stale 데이터 발생.
- **수정 방안**: 현재 단계에서는 기능적으로 동작하므로 허용 가능. 향후 content 자체의 해시로 전환하거나, 동기화 시 해당 페이지의 기존 청크를 삭제 후 재삽입하는 cleanup 로직 추가 고려.

### Medium

#### M-1. `_get_client()` 호출마다 새 OpenAI 클라이언트 생성

- **파일**: `backend/app/rag/embedder.py:18-24`
- **내용**: `embed_chunks()`와 `embed_query()` 호출 시마다 `openai.AsyncOpenAI()` 인스턴스가 새로 생성됨. 연결 풀링이 재사용되지 않음.
- **수정 방안**: 모듈 레벨 캐싱 적용 (chroma.py의 `get_chroma_client()`와 동일 패턴).

```python
_openai_client: openai.AsyncOpenAI | None = None

def _get_client() -> openai.AsyncOpenAI:
    global _openai_client
    if _openai_client is None:
        settings = get_settings()
        _openai_client = openai.AsyncOpenAI(
            api_key=settings.OPENAI_API_KEY,
            base_url=settings.OPENAI_BASE_URL,
        )
    return _openai_client
```

### Low

#### L-1. `embed_chunks()`에서 대량 ID 일괄 조회 시 ChromaDB 제한

- **파일**: `backend/app/rag/embedder.py:59`
- **내용**: `collection.get(ids=all_ids, include=[])`로 전체 chunk_id를 한 번에 조회. 수천 개 청크가 있으면 단일 요청이 과도하게 클 수 있음.
- **영향**: 소규모에서는 문제 없으나, 확장 시 배치 분할 고려 필요.

---

## T11. 그래프 구축 파이프라인 (`graph_builder.py`, 212줄)

### High

#### H-1. Neo4j 관계 타입이 스키마와 불일치

- **파일**: `backend/app/rag/graph_builder.py` 전반 vs `backend/app/core/neo4j_schema.cypher:27-31`
- **내용**: 스키마에 정의된 관계 타입과 구현이 다름.

| 스키마 (cypher 주석) | 구현 (graph_builder.py) | 차이 |
|---|---|---|
| `(Page)-[:CHILD_OF]->(Page)` | `(child)-[:HAS_PARENT]->(parent)` | 이름만 다름 |
| `(Chunk)-[:PART_OF]->(Page)` | `(p)-[:HAS_CHUNK]->(c)` | 이름 + **방향 반대** |

- **영향**: T13(그래프 검색)에서는 `HAS_PARENT`, `HAS_CHUNK`를 사용하여 구현체 기준으로 작성됨. 스키마와의 불일치가 유지보수 시 혼란을 유발.
- **수정 방안**: 스키마 주석을 구현에 맞게 `HAS_PARENT`, `HAS_CHUNK`로 업데이트. T13이 이미 구현체 기준으로 작성되었으므로 구현을 변경하는 것보다 스키마를 맞추는 것이 비용이 낮음.

#### H-2. `build_page_graph()` 내부 6개 쿼리의 트랜잭션 원자성 부재

- **파일**: `backend/app/rag/graph_builder.py:95-212`
- **내용**: 한 페이지에 대해 6개의 `await session.run()`이 순차 실행. Neo4j `AsyncSession`의 auto-commit 모드에서 각 `run()`은 **별도 트랜잭션**. 3번째 쿼리(라벨)에서 실패하면 1-2번(페이지 노드, Space 관계)만 생성된 불완전 그래프가 잔류.
- **수정 방안**: `async with session.begin_transaction() as tx:`로 감싸 원자적 실행. 또는 병합 가능한 쿼리(1+2번 Page+Space)를 단일 Cypher로 합쳐 round-trip 감소.

```python
async with get_neo4j_session() as session:
    async with session.begin_transaction() as tx:
        await tx.run(...)  # 1. Page
        await tx.run(...)  # 2. Space + BELONGS_TO
        # ...
        await tx.commit()
```

### Medium

#### M-2. 설계 문서의 "작성자" 노드가 구현에서 누락

- **파일**: `backend/app/rag/graph_builder.py`, `docs/design.md:100`
- **내용**: 설계 문서에 "노드: 컨플루언스 페이지, 섹션(청크), 스페이스, 라벨, **작성자**"로 정의되어 있으나, 구현에서 `author`는 Page의 속성으로만 저장됨. Author 노드와 관계(예: `AUTHORED_BY`)가 없음.
- **영향**: "같은 작성자의 다른 문서" 탐색 불가. 현 단계에서는 검색에 필수적이지 않으므로 보류 가능.
- **수정 방안**: 설계 문서를 현실에 맞게 수정하거나, 향후 Author 노드를 추가.

#### M-3. Neo4j Chunk 노드에 `page_id` 속성 없음 — 스키마 인덱스 무용

- **파일**: `backend/app/rag/graph_builder.py:183-189`, `backend/app/core/neo4j_schema.cypher:23-24`
- **내용**: 스키마에 `CREATE INDEX chunk_page_id_index FOR (c:Chunk) ON (c.page_id)` 인덱스가 있으나, Chunk 노드에는 `chunk_id`, `content`, `token_count`, `breadcrumb` 속성만 존재. `page_id`가 없어 인덱스가 무용.
- **수정 방안**: Chunk 노드에 `page_id` 속성을 추가하거나, 스키마에서 해당 인덱스를 제거.

### Low

#### L-2. `_parse_internal_links()`가 외부 링크의 `/pages/` 패턴도 매칭 가능

- **파일**: `backend/app/rag/graph_builder.py:41`
- **내용**: `re.search(r"/pages/(\d+)", href)`는 `https://external-site.com/pages/123` 같은 외부 URL도 매칭. Confluence Cloud URL인지 검증하지 않음.
- **영향**: 실제로 Confluence 저장 포맷에서 외부 링크에 `/pages/숫자` 패턴이 등장할 확률은 매우 낮으므로 실질적 위험은 낮음.
- **수정 방안**: `href.startswith("/")` 또는 Confluence 도메인 체크를 추가하면 안전.

---

## T12. 벡터 검색 모듈 (`vector_search.py`, 94줄)

### Medium

#### M-4. 설계 스펙의 라벨 필터링 미구현

- **파일**: `backend/app/rag/vector_search.py:20-28`
- **내용**: 개발 프로세스에 "메타데이터 필터링 (**스페이스, 라벨**)"이 명시되어 있으나, `search()` 함수는 `space_key` 필터만 지원. `labels` 필터 파라미터가 없음.
- **영향**: T14(AgentRAG) 검색 에이전트에서 라벨 기반 필터링을 사용하려면 추가 구현 필요.
- **수정 방안**: `labels` 파라미터를 추가하고 ChromaDB의 `$contains` 또는 `$eq` 조건 활용. 또는 T14 구현 시 필요에 따라 추가.

```python
async def search(
    query: str,
    k: int = 5,
    min_score: float = 0.3,
    space_key: str | None = None,
    labels: list[str] | None = None,  # 추가
) -> list[SearchResult]:
```

### 양호한 점 (T12)

| 항목 | 평가 |
|------|------|
| **코사인 유사도 변환** | ChromaDB distance(1-similarity)를 similarity로 정확히 변환 |
| **min_score 필터링** | 노이즈 제거를 위한 최소 유사도 임계값 지원 |
| **SearchResult 데이터클래스** | chunk_id, content, score, metadata를 깔끔하게 구조화 |
| **where 조건부 적용** | space_key가 None일 때 where 절 생략으로 전체 검색 가능 |
| **로깅** | 필터링 전후 결과 수를 기록하여 디버깅 용이 |

---

## T13. 그래프 검색 모듈 (`graph_search.py`, 173줄)

### Low

#### L-3. 관계별 가중치 설정 미구현

- **파일**: `backend/app/rag/graph_search.py` 전반
- **내용**: 개발 프로세스에 "관계 유형별 가중치 설정 가능"이 명시되어 있으나, 현재 구현은 모든 관계를 동등하게 취급. `LINKS_TO`로 연결된 이웃과 `same_label`로 연결된 이웃의 중요도 차이가 없음.
- **영향**: T14(AgentRAG)에서 가중치 기반 정렬/필터링이 불가. 다만 `relation` 필드에 관계 유형이 기록되어 있으므로 호출부에서 후처리로 가중치 적용 가능.
- **수정 방안**: T14 구현 시 필요에 따라 가중치 파라미터 추가. 또는 현재 구조에서 호출부 후처리로 대응.

### 양호한 점 (T13)

| 항목 | 평가 |
|------|------|
| **GraphContext 데이터클래스** | page_id, title, url, relation, chunks를 명확히 구조화 |
| **3가지 관계 유형 탐색** | LINKS_TO, HAS_PARENT, HAS_LABEL(공유 라벨) — 설계 문서의 "동일 라벨 공유" 포함 |
| **중복 제거** | `seen` dict로 동일 페이지의 중복 방지, 첫 번째 관계 우선 |
| **N-hop 파라미터** | `max_hops` 파라미터로 탐색 깊이 제어 (기본 2-hop, 설계 일치) |
| **양방향 탐색** | `[:LINKS_TO*1..$hops]-` 무방향 패턴으로 양방향 링크 모두 탐색 |
| **`get_page_chunks()` 분리** | 이웃 페이지의 청크 내용을 별도 함수로 조회 — T14에서 컨텍스트 구성에 활용 가능 |
| **시드 제외** | 시드 페이지 자체를 결과에서 제외하여 중복 컨텍스트 방지 |

---

## 전체 양호한 점

| 항목 | 평가 |
|------|------|
| **임베딩 배치 처리** | 100개 단위 배치, 설계 스펙과 일치 (`embedder.py`) |
| **중복 스킵 로직** | 기존 chunk_id 사전 조회로 불필요한 API 호출 방지 (`embedder.py`) |
| **MERGE 쿼리 일관성** | 모든 노드/관계가 MERGE로 멱등성 보장 (`graph_builder.py`) |
| **라벨/링크/청크 UNWIND 배치** | N+1 쿼리 없이 배치 처리 (`graph_builder.py`) |
| **내부 링크 파싱 2패턴** | Confluence Cloud URL path + legacy query-string 패턴 모두 처리 |
| **`embed_query()` 분리** | T12에서 바로 호출 가능한 인터페이스 (`embedder.py`) |
| **하이브리드 검색 기반** | 벡터(T12) + 그래프(T13)가 독립 모듈로 분리, T14에서 조합 가능 |

---

## 설계 문서 대비 체크리스트

| 개발 프로세스 항목 | 구현 상태 | 비고 |
|-------------------|-----------|------|
| T10: text-embedding-3-small 모델 | 완료 | `embedder.py:14` |
| T10: ChromaDB 벡터+메타데이터 저장 | 완료 | upsert with metadata |
| T10: 배치 처리 (max 100) | 완료 | `_BATCH_SIZE = 100` |
| T10: 이미 임베딩된 청크 스킵 | **부분** | chunk_id 기반 (설계: content_hash) |
| T11: 페이지/청크 Neo4j 노드 생성 | 완료 | MERGE 쿼리 |
| T11: 페이지 간 링크 엣지 | 완료 | LINKS_TO |
| T11: 부모-자식 관계 엣지 | 완료 | HAS_PARENT (스키마 주석: CHILD_OF) |
| T11: 라벨 관계 엣지 | 완료 | HAS_LABEL |
| T11: HTML 내부 링크 파싱 | 완료 | BeautifulSoup, 2패턴 |
| T11: MERGE로 중복 방지 | 완료 | 전체 쿼리 |
| T12: 질문 임베딩 → ChromaDB 유사 검색 | 완료 | `embed_query()` + `collection.query()` |
| T12: top-k 결과 반환 (기본 k=5) | 완료 | `search(k=5)` |
| T12: 코사인 유사도 | 완료 | distance → similarity 변환 |
| T12: 최소 유사도 임계값 | 완료 | `min_score=0.3` |
| T12: 메타데이터 필터링 (스페이스) | 완료 | `space_key` 파라미터 |
| T12: 메타데이터 필터링 (라벨) | **미구현** | M-4 참조 |
| T13: 시드 페이지 기점 이웃 탐색 | 완료 | `search_neighbors()` |
| T13: N-hop 관계 탐색 (기본 2-hop) | 완료 | `max_hops=2` |
| T13: 관련 페이지/청크 수집 | 완료 | `get_page_chunks()` |
| T13: 관계 유형별 가중치 설정 | **미구현** | L-3 참조, relation 필드로 후처리 가능 |

---

## 후속 조치

- **T14 착수 전 필수**: H-1 (Neo4j 관계 타입 스키마 주석 통일) — T13이 구현체 기준이므로 스키마 주석을 수정하는 방향 권장
- **T14 착수 전 권장**: H-2 (그래프 구축 트랜잭션 원자성) — 불완전 그래프 방지
- **T14 착수 전 권장**: M-3 (Chunk.page_id 인덱스 정리) — 무용 인덱스 제거 또는 속성 추가
- **성능 개선 시**: M-1 (OpenAI 클라이언트 캐싱), H-3 (chunk_id 재생성 + stale 데이터)
- **T14 구현 중 판단**: M-4 (라벨 필터링), L-3 (관계 가중치) — AgentRAG 설계 시 필요 여부 결정
- **설계 정합성**: M-2 (Author 노드) — 설계 문서 수정 또는 구현 추가

---

## 수정 이력

| 항목 | 상태 | 조치 내용 |
|------|------|-----------|
| H-1 | 수정완료 | neo4j_schema.cypher 관계 주석을 구현에 맞게 수정 (`CHILD_OF`→`HAS_PARENT`, `PART_OF`→`HAS_CHUNK`, 방향 수정) |
| H-2 | 수정완료 | `build_page_graph()`의 6개 쿼리를 명시적 트랜잭션(`begin_transaction`)으로 감싸 원자적 실행 |
| H-3 | 보류 | chunk_id 재생성 이슈 — 현재 동작하므로 향후 content 해시 전환 또는 cleanup 로직 추가 시 대응 |
| M-1 | 수정완료 | `embedder.py`에 모듈 레벨 OpenAI 클라이언트 캐싱 적용. T14 에이전트(analyzer, generator, verifier)에도 동일 패턴 적용 |
| M-2 | 보류 | Author 노드 미구현 — 현 단계 검색에 필수 아님, 설계 문서 정합성 향후 처리 |
| M-3 | 수정완료 | Chunk 노드에 `page_id` 속성이 없으므로 무용 인덱스(`chunk_page_id_index`) 제거 |
| M-4 | 보류 | 라벨 필터링 — T14에서 미사용, 향후 필요시 추가 |
| L-1 | 현행유지 | 대량 ID 일괄 조회 — 소규모에서 문제없음, 확장 시 배치 분할 고려 |
| L-2 | 현행유지 | 외부 링크 오매칭 — 실질적 위험 매우 낮음 |
| L-3 | 현행유지 | 관계별 가중치 — `relation` 필드로 호출부 후처리 가능 |
