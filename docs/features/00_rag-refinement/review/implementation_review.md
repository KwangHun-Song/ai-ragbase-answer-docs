# RAG 정교화 — 구현 코드 리뷰

> 리뷰 대상: RAG 정교화(Contextual Chunk Indexing) 구현 완료 후 + 2차 변경사항 반영
> 리뷰 기준: `6d2dc17` 이후 워킹 디렉토리 전체 변경사항

---

## 총평

핵심 요구사항(subtitle + context_summary 생성, PostgreSQL 캐싱, ChunkWithContext 파이프라인 통합)이 구현됐다. H-1, M-1, M-2는 올바르게 수정됐고, `ancestor_path` 추가·`space_key` 버그 수정·v1 API 도입 등 2차 변경도 전반적으로 올바르다. 다만 이전 리뷰에서 지적한 L-1·N-7은 미수정 상태이며, `_get_page_stubs_v1`에서 신규 dead variable가 발견됐다.

---

## 이전 이슈 처리 현황

| 이슈 | 심각도 | 결과 |
|------|--------|------|
| H-1: AsyncSession 동시 접근 | Critical | ✅ 해결 — 청크별 독립 `get_session_ctx()` 사용 |
| H-2: subtitle 폴백 영구 캐시 | Important | ⚠️ 부분 해결 (아래 H-2 항목 참조) |
| M-1: 순차 페이지 처리 | Important | ✅ 해결 — `asyncio.gather + page_sem(20)` |
| M-2: temperature=0.3 | Important | ✅ 해결 — 파라미터 제거 |
| M-3: passthrough 구조 손실 | Important | ❌ 미해결 (범위 확대됨) |
| L-1: message.content None 미확인 | Important | ❌ 미해결 |
| L-2: summarizer.py 단위 테스트 없음 | Minor | ❌ 미반영 (별도 계획 필요) |

---

## 이슈 목록

### [Important] L-1 미해결 — message.content None 미확인

**파일**: `backend/app/rag/summarizer.py` 72번, 116번 줄

```python
return response.choices[0].message.content.strip()
```

`message.content`가 `None`이면 `AttributeError` 발생 → 외부 `except`에서 잡혀 폴백 모델 재호출. 콘텐츠 필터링이나 `tool_calls` finish_reason 등으로 `None`이 반환될 수 있으며, 이 경우 불필요한 추가 LLM 호출이 발생한다.

`_generate_subtitle`은 호출부에서 빈 문자열 방어가 있어 피해가 제한적이나, `_generate_chunk_summary`는 `AttributeError`가 `raise`되어 `summary = chunk.content[:300]` 폴백으로 처리된다. 작동은 하지만 의도가 불명확하고 로그에 `AttributeError`가 기록되어 혼란스럽다.

**수정 방향**:
```python
content = response.choices[0].message.content
return content.strip() if content else ""
```

---

### [Important] H-2 잔여 — on_conflict_do_update where 절 dead code

**파일**: `backend/app/rag/summarizer.py` 232~235번 줄

```python
where=(
    (ChunkContext.subtitle == None)  # noqa: E711  ← dead code (nullable=False)
    | (ChunkContext.subtitle == "")
    | (ChunkContext.context_summary == None)  # noqa: E711  ← dead code
    | (ChunkContext.context_summary == "")
),
```

`subtitle`, `context_summary`는 모델·마이그레이션 양쪽에서 `nullable=False`이므로 `== None` 조건은 DB에서 절대 참이 될 수 없다. `noqa: E711` 주석이 추가된 것으로 보아 린터 경고를 인지하고 있다. 의도적 유지라면 인라인 주석으로 이유를 명시해야 한다.

**수정 방향**: `== None` 조건 제거, 또는 아래 주석 추가:
```python
# nullable=False이므로 == None은 항상 False이나, 방어적 표현으로 유지
```

---

### [Important] N-1 — 중첩 Semaphore로 최대 220개 동시 LLM 요청

**파일**: `backend/app/sync/scheduler.py` 319번 줄

```python
page_sem = asyncio.Semaphore(20)  # 20 페이지 동시 요약 (B안: 병렬도 증가)
```

`page_sem(20)` × 내부 `chunk_sem(10)` = 최대 200 청크 요약 + 20 subtitle = **최대 220개 동시 LLM 요청**. LiteLLM 프록시·AWS Bedrock의 RPM/TPM 한도 초과 시 예외 발생 → `_summarize_page`의 `except`가 해당 페이지 전체를 `[]`로 조용히 스킵할 수 있다.

의도적 결정이라면 결정 근거와 rate limit 영향을 주석에 반드시 명시해야 한다.

**수정 방향 (주석 추가)**:
```python
# page_sem=20, chunk_sem=10 → 최대 200 동시 LLM 요청 가능
# LiteLLM 프록시 RPM 설정 확인 후 조정 필요. rate limit 초과 시 페이지 단위로 스킵됨.
page_sem = asyncio.Semaphore(20)
```

---

### [Important] M-3 미해결 — passthrough 구조 손실 + docstring 미반영

**파일**: `backend/app/rag/chunker.py` 231번 줄, `backend/app/rag/summarizer.py` 125~145번 줄

passthrough 청크의 `extract_plain_text()`가 테이블·코드 구조를 제거하는 trade-off가 여전히 코드 주석으로 명시되지 않았다.

추가로, `generate_context()`에 `ancestor_path` 파라미터가 추가됐지만 docstring Args 섹션에 반영되지 않았다.

**수정 방향 (chunker.py 주석)**:
```python
# passthrough: 2048 토큰 이하 단일 청크.
# get_text()로 구조(테이블/코드)가 손실되나, 짧은 페이지는 구조 의존도가 낮아 허용한다.
full_text = extract_plain_text(html)
```

**수정 방향 (summarizer.py docstring)**:
```
ancestor_path: 페이지의 조상 경로 ("조상1 / 조상2 / 페이지제목").
               캐시 미스 로그의 display_name으로만 사용되며 DB에 저장되지 않음.
```

---

### [Important] 신규 N-8 — `_get_page_stubs_v1`의 `start` dead variable

**파일**: `backend/app/sync/confluence_client.py` `_get_page_stubs_v1` 함수

```python
start = 0           # ← 선언됨
limit = 200
...
next_params: dict | None = {
    ...
    "start": start,  # ← 초기 요청에서만 사용, 이후 증가하지 않음
    ...
}
# 이후 반복에서 next_params = None으로 설정 → start는 다시 사용되지 않음
```

`start` 변수가 초기 요청의 `next_params`에 포함된 후 while 루프에서 증가하거나 재사용되지 않는다. 실제 오프셋 제어는 `next_link`에 위임되므로 `start` 변수는 불필요하다.

**수정 방향**: `start` 변수 제거, `next_params`에 리터럴 `0` 인라인:
```python
next_params: dict | None = {
    "spaceKey": space_key,
    "type": "page",
    "status": "current",
    "limit": limit,
    "start": 0,
    "expand": "version,ancestors",
}
```

---

### [Minor] N-7 미해결 — run_sync.py dead 변수

**파일**: `scripts/run_sync.py` `update_space_status` 함수 내

```python
status_cell = f" {new_status} "   # 미사용
name_cell = f" {parts[4].split('(')[0].strip()}"  # 미사용
```

두 변수 모두 할당 후 미사용. 이전 리뷰에서 지적됐으나 미수정.

---

### [Minor] 신규 N-9 — `_paginate` 동일 링크 신규 데이터 로그 레벨

**파일**: `backend/app/sync/confluence_client.py` `_paginate` 함수

```python
elif next_link == prev_next_link:
    logger.info(
        "[paginate] 동일한 next 링크지만 신규 데이터 %d건, 계속 진행...",
        len(new_items), page_num,
    )
```

동일 cursor에서 다른 데이터가 반환되는 것은 Confluence API 비정상 동작이다. `info` 레벨은 일상적 로그와 구분되지 않아 운영 중 발견이 늦을 수 있다.

**수정 방향**: `logger.info` → `logger.warning`으로 격상.

---

## 2차 변경사항 검토 결과 (올바른 항목)

| 항목 | 평가 |
|------|------|
| `ancestor_path` 파라미터 추가 및 전달 흐름 | ✅ 일관성 확인됨 |
| `counter[0]` asyncio 원자성 | ✅ 기술적으로 정확 (단일 스레드, await 없이 증가) |
| `existing.space_key` 버그 수정 | ✅ 두 경로(insert/update) 모두 일관되게 처리됨 |
| `_paginate` `seen_ids` 중복 감지 | ✅ 무한 루프 방어 강화 |
| SKIP_TITLE_PATTERNS 확장 | ✅ 합리적, 조상 포함 매칭 동작 인지 필요 |
| `_get_page_stubs_v1` v1 API 도입 | ✅ v2 cursor 버그 근본 우회, 변환 포맷 일치 확인 |

---

## 수정 우선순위

| 우선순위 | 이슈 | 파일 | 작업량 |
|---------|------|------|--------|
| 1 | L-1: `message.content` None 가드 | `summarizer.py` 72, 116번 줄 | 2줄 수정 |
| 2 | N-1: page_sem 결정 근거 주석 | `scheduler.py` 319번 줄 | 주석 추가 |
| 3 | H-2: `== None` dead code 주석 또는 제거 | `summarizer.py` 232~235번 줄 | 2~4줄 |
| 4 | M-3: passthrough trade-off 주석 + docstring | `chunker.py`, `summarizer.py` | 주석 추가 |
| 5 | N-8: `start` dead variable 제거 | `confluence_client.py` | 1줄 제거 |
| 6 | N-7: dead 변수 제거 | `run_sync.py` | 2줄 제거 |
| 7 | N-9: `_paginate` 로그 레벨 격상 | `confluence_client.py` | 1줄 수정 |
