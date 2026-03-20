# RAG 정교화 — 코드 리뷰

## 총평

설계 문서에 충실하게 구현되었으며 전체 파이프라인 연결(chunker → summarizer → embedder → scheduler)이 깔끔하다. `--force` 플래그, 캐시 조회, 폴백 처리 등 설계에서 미명시된 부분도 합리적으로 채워졌다. 리뷰 시점 이후 코드가 업데이트되어 H-1, M-1, M-2는 이미 수정 완료되었다. H-2, M-3, L-1은 이 리뷰에서 수정하였다.

---

## 이슈 목록

### [H] 고심도

#### ~~H-1. `asyncio.gather` 내부에서 단일 AsyncSession을 동시에 commit/rollback~~ ✅ 수정 완료

**파일**: `backend/app/rag/summarizer.py`

**상태**: 코드 작성 시점에 이미 수정 완료. `_process_chunk` 내부에서 `get_session_ctx()`로 청크별 독립 세션을 생성하여 shared session 동시 접근 문제가 없다.

```python
async with get_session_ctx() as write_session:
    await write_session.execute(pg_insert(ChunkContext).values(...).on_conflict_do_update(...))
    await write_session.commit()
```

---

#### H-2. subtitle 생성 실패 시 폴백 값이 캐시에 영구 저장됨 ✅ 수정 완료

**파일**: `backend/app/rag/summarizer.py`

subtitle 생성이 실패하면 `page_title`로 폴백되고, 이 상태에서 DB에 저장되면 다음 재동기화 시 캐시 히트로 처리되어 실제 LLM 호출 없이 폴백 subtitle이 영구 사용되는 문제가 있었다.

**적용된 수정**: `subtitle_fallback` 플래그를 도입하여 LLM 실패(예외 또는 빈 응답) 시 DB 캐시 저장을 건너뛴다. 이후 동일 content_hash로 재동기화 시 캐시 미스가 발생하여 LLM을 재시도한다.

```python
subtitle_fallback = False
try:
    subtitle = await _generate_subtitle(...)
    if not subtitle:
        subtitle = page_title
        subtitle_fallback = True
except Exception as e:
    subtitle = page_title
    subtitle_fallback = True

# _process_chunk 내부:
if subtitle_fallback:
    return ChunkWithContext(...)  # DB 저장 없이 반환

# 정상 케이스만 DB 저장
async with get_session_ctx() as write_session:
    ...
```

---

### [M] 중간

#### ~~M-1. `generate_context()`가 페이지별 순차 호출 — Semaphore(10) 활용도 저하~~ ✅ 수정 완료

**파일**: `backend/app/sync/scheduler.py`

**상태**: 코드 작성 시점에 이미 수정 완료. `_summarize_page()` 래퍼를 도입하여 `asyncio.gather`로 모든 페이지를 병렬 처리하며, `page_sem = asyncio.Semaphore(20)`으로 동시 실행 수를 제한한다.

```python
results = await asyncio.gather(*[_summarize_page(p) for p in changed_pages])
```

---

#### ~~M-2. summarizer에서 `temperature` 파라미터 사용 — LiteLLM 호환성 위험~~ ✅ 수정 완료

**파일**: `backend/app/rag/summarizer.py`

**상태**: 코드 작성 시점에 이미 수정 완료. `temperature` 파라미터가 없으며, `extra_body={"drop_params": True}`를 사용하여 LiteLLM 프록시 호환성을 확보하였다.

---

#### M-3. passthrough 경로의 청크 content가 평문 — 구조 손실 ✅ 수정 완료

**파일**: `backend/app/rag/chunker.py`

passthrough 경로(전체 페이지 ≤ 2048 토큰)에서 `extract_plain_text()`만 사용하여 테이블·코드 블록 구조가 사라지는 문제가 있었다. Generator에 전달되는 청크 내용(97.3% 케이스)에서 구조 정보가 누락되어 답변 품질에 영향을 주었다.

**적용된 수정**: 토큰 수 체크는 `extract_plain_text()`로 유지하고, 실제 청크 내용은 `_collect_sections()`로 구조를 보존한 텍스트를 사용한다.

```python
full_text = extract_plain_text(html)  # 토큰 수 체크용
if count_tokens(full_text) <= WHOLE_PAGE_TOKENS:
    sections = _collect_sections(html, meta.title)
    structured = "\n\n".join(s.text for s in sections if not s.is_empty) or full_text
    return [_make_chunk(structured, meta.title, meta, 0)]
```

> **주의**: 구조 보존 텍스트는 평문과 내용이 다를 수 있어 `chunk_id`가 변경된다. 기존 ChromaDB의 passthrough 청크는 --force 재동기화 후 구버전 chunk_id가 남을 수 있으므로, 필요 시 컬렉션 초기화 후 전체 재동기화를 고려한다.

---

### [L] 경미

#### L-1. LLM 응답 `content` None 미확인 ✅ 수정 완료

**파일**: `backend/app/rag/summarizer.py`

`message.content`가 `None`일 때 `AttributeError` 발생 가능 문제. 외부 `try/except`에서 잡히지만 의도를 명시적으로 드러내도록 수정하였다.

```python
content = response.choices[0].message.content or ""
return content.strip()
```

---

#### L-2. `summarizer.py` 단위 테스트 없음

캐시 히트/미스, subtitle 폴백, DB UPSERT 충돌 처리 등 핵심 분기가 많지만 테스트가 없다. `conftest.py`에 이미 `mock_openai`, `mock_neo4j` 픽스처가 있으므로 유사한 패턴으로 `mock_db_session` 픽스처를 추가하면 커버 가능하다.

---

## 잘 된 점

- `ChunkWithContext` 데이터클래스 도입으로 `Chunk` → 임베딩 흐름이 타입 안전하게 분리됨
- `generate_context()` 시그니처에서 `page_html` → `page_text`로 변경하여 설계 리뷰 M-1 반영됨
- `--force` 플래그가 change detection만 스킵하고 chunk_contexts 캐시는 재사용 — 비용 효율적인 선택
- `on_conflict_do_nothing`으로 동시성 충돌을 방어하는 DB 저장 패턴
- ChromaDB 기존 chunk_id 스킵 로직이 summarizer와 embedder 양쪽에서 모두 작동하여 불필요한 중복 처리 방지
- `models/__init__.py`에 `ChunkContext` 등록 누락 없음
- Alembic downgrade 경로(`drop_index`, `drop_table`)가 올바르게 구현됨
