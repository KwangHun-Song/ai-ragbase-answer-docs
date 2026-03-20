# Phase 3 코드 리뷰

## 리뷰 정보

- **리뷰 일시**: 2026-02-27
- **리뷰 대상 커밋**: `8b55142` (T7), `1d73522` (T8+T9)
- **리뷰 범위**: T7(Confluence API 클라이언트), T8(청킹 파이프라인), T9(동기화 스케줄러)
- **변경 파일**: 8개 파일, +750줄

---

## 리뷰 결과 요약

| 심각도 | 건수 | 핵심 |
|--------|------|------|
| **Critical** | 0 | — |
| **High** | 3 | 미사용 import(chunker), DB 세션 anti-pattern, 페이지별 개별 commit |
| **Medium** | 4 | 미사용 import(urllib), 라벨 N+1 API 호출, API rate limit 미처리, .env.example 누락 |
| **Low** | 3 | 섹션 병합 시 breadcrumb 유실, _Section.is_empty 비효율, sync 에러 핸들링 이중 실패 |

---

## High

### H-1. scheduler.py에서 chunk_confluence_html 미사용 import

- **파일**: `backend/app/sync/scheduler.py:21`
- **내용**: `from app.rag.chunker import chunk_confluence_html`이 import되었으나 `sync_space()` 함수에서 한 번도 사용되지 않는다. 동기화 로직은 페이지 메타데이터를 PostgreSQL에 upsert하지만, **청크를 생성하거나 ChromaDB에 저장하는 로직이 없다**.
- **영향**: Phase 4(임베딩 파이프라인)에서 연결할 예정이라면 의도적 미완성이지만, 현재 상태에서는 dead import이다. `compute_content_hash`도 import되어 있으나 사용되지 않는다 (클라이언트에서 이미 hash를 계산하여 전달).
- **수정 방안**: 미사용 import를 제거하거나, Phase 4를 위한 TODO 주석을 명시한다.

```python
# 제거 대상
from app.rag.chunker import chunk_confluence_html  # 미사용
from app.sync.confluence_client import ConfluenceClient, compute_content_hash  # compute_content_hash 미사용
```

### H-2. DB 세션 획득 anti-pattern

- **파일**: `backend/app/sync/scheduler.py:35-38`
- **내용**: `get_session()`은 `async generator`이나, `__anext__()`로 직접 호출하여 세션을 꺼내고 있다. 이 방식은 generator의 cleanup(`finally` 블록, context manager)을 우회하므로, 예외 발생 시 세션이 제대로 정리되지 않을 수 있다.

```python
async def _get_db_session() -> AsyncSession:
    gen = get_session()
    return await gen.__anext__()  # ← generator cleanup 우회
```

- **수정 방안**: 스케줄러 전용 세션 팩토리를 만들거나, database.py에 비-DI용 context manager를 추가한다.

```python
# database.py에 추가
from contextlib import asynccontextmanager

@asynccontextmanager
async def get_session_ctx() -> AsyncGenerator[AsyncSession, None]:
    if _async_session_factory is None:
        raise RuntimeError("Database engine is not initialized.")
    async with _async_session_factory() as session:
        yield session

# scheduler.py에서 사용
async def sync_space(space_key: str) -> dict:
    async with get_session_ctx() as session:
        ...
```

### H-3. 동기화 루프에서 페이지마다 개별 commit

- **파일**: `backend/app/sync/scheduler.py:90-91, 119`
- **내용**: `sync_space()` 루프 내에서 **매 페이지마다 `await session.commit()`**을 호출한다. 변경이 없는 페이지(skip)도 commit한다. 100페이지 스페이스를 동기화하면 최소 100번 DB round-trip이 발생한다.
- **영향**: 동기화 성능 저하. 설계 문서의 비기능 요구사항(응답 속도)에 영향을 줄 수 있다.
- **수정 방안**: 배치 commit으로 변경한다 (예: N페이지마다 또는 루프 종료 후 일괄).

```python
BATCH_SIZE = 50

for i, page_data in enumerate(pages):
    # ... upsert logic ...
    processed += 1
    if i % BATCH_SIZE == 0:
        history.processed_pages = processed
        await session.commit()

# 루프 종료 후 최종 commit
history.processed_pages = processed
await session.commit()
```

---

## Medium

### M-1. confluence_client.py 미사용 import

- **파일**: `backend/app/sync/confluence_client.py:11`
- **내용**: `from urllib.parse import urlencode, urlparse, parse_qs` — 세 함수 모두 사용되지 않는다.
- **수정 방안**: 해당 import 라인을 삭제한다.

### M-2. 라벨 조회 N+1 API 호출

- **파일**: `backend/app/sync/confluence_client.py:186-190`, `backend/app/sync/scheduler.py:68-72`
- **내용**: 라벨을 페이지별로 개별 API 호출(`get_page_labels`)로 조회한다. 100페이지 스페이스에서 100번의 추가 HTTP 요청이 발생한다. `fetch_all_pages()`와 `sync_space()` 두 곳에서 동일한 N+1 패턴이 중복된다.
- **영향**: Confluence API rate limit에 도달할 위험. 동기화 시간 증가.
- **수정 방안**:
  - Confluence REST API v2에서 페이지 조회 시 `include=labels` 파라미터를 지원하는지 확인. 지원하면 한 번의 요청으로 해결 가능.
  - 불가능하면 `asyncio.gather`로 라벨 조회를 병렬화하되, 동시 요청 수를 제한한다 (`asyncio.Semaphore`).

### M-3. Confluence API 호출에 retry/rate-limit 미처리

- **파일**: `backend/app/sync/confluence_client.py` 전반
- **내용**: httpx 클라이언트에 retry 로직이 없다. Confluence API가 429(Too Many Requests)나 5xx를 반환하면 즉시 실패한다.
- **수정 방안**: `httpx`의 transport에 retry를 추가하거나, `tenacity` 라이브러리를 사용한다.

```python
import httpx
transport = httpx.AsyncHTTPTransport(retries=3)
self._client = httpx.AsyncClient(transport=transport, ...)
```

### M-4. `SYNC_INTERVAL_HOURS`가 `.env.example`에 누락

- **파일**: `backend/app/core/config.py:36`, `.env.example`
- **내용**: `config.py`에 `SYNC_INTERVAL_HOURS: int = 6`이 추가되었으나, `.env.example`에 해당 변수가 문서화되지 않았다.
- **수정 방안**: `.env.example`에 추가한다.

```bash
# Sync
SYNC_INTERVAL_HOURS=6
```

---

## Low

### L-1. 청크 병합 시 breadcrumb 유실

- **파일**: `backend/app/rag/chunker.py:257-267`
- **내용**: 512 토큰 미만의 작은 섹션이 병합될 때, 첫 번째 섹션의 breadcrumb만 유지되고 이후 섹션의 breadcrumb은 사라진다. 예를 들어 "2.2 데이터베이스" 섹션과 "배포 전략" 섹션이 병합되면, breadcrumb은 "2.2 데이터베이스"만 남는다.
- **수정 방안**: 병합된 청크의 breadcrumb에 양쪽을 모두 포함하거나, 상위 공통 breadcrumb을 사용한다. 또는 현재 동작을 의도적으로 문서화한다.

### L-2. `_Section.is_empty` 비효율

- **파일**: `backend/app/rag/chunker.py:122-124`
- **내용**: `add()` 메서드에서 이미 `strip()` 후 빈 문자열을 필터링하므로, `self.parts`에는 항상 비어있지 않은 문자열만 존재한다. `is_empty`의 `any(p.strip() for p in self.parts)`는 불필요한 재검사이다.
- **수정 방안**: `return len(self.parts) == 0`으로 단순화한다.

### L-3. sync 에러 핸들링 이중 실패 가능성

- **파일**: `backend/app/sync/scheduler.py:135-141`
- **내용**: `except` 블록에서 `await session.commit()`을 호출하는데, DB 연결 자체가 끊어진 상태라면 이 commit도 실패하여 원래 에러가 가려질 수 있다.
- **수정 방안**: exception handler 내의 commit을 try/except로 감싼다.

```python
except Exception as exc:
    try:
        history.status = SyncStatus.failed
        history.error_message = str(exc)[:1000]
        history.completed_at = datetime.now(timezone.utc)
        await session.commit()
    except Exception:
        logger.error("Failed to record sync failure for space %s", space_key)
    raise
```

---

## 양호한 점

| 항목 | 평가 |
|------|------|
| **ConfluenceClient 설계** | async context manager 지원, 깔끔한 `__aenter__`/`__aexit__` 구현 |
| **페이지네이션 일반화** | `_paginate()` 메서드로 Confluence API v2의 `_links.next` 기반 페이지네이션을 일반화 |
| **변경 감지** | `content_hash`(SHA-256)로 페이지 변경 감지, 불필요한 재처리 방지 |
| **청킹 알고리즘** | 구조 인식(헤딩/테이블/코드블록), breadcrumb 계층 추적, 토큰 기반 크기 제어가 설계 문서와 정확히 일치 |
| **스케줄러 설계** | `init_scheduler()`/`shutdown_scheduler()`로 lifecycle 관리, lifespan에 통합 |
| **수동 트리거** | `trigger_sync()` 함수로 API에서 수동 동기화 가능, 스페이스별 결과 반환 |
| **에러 격리** | `run_sync_job()`에서 개별 스페이스 실패가 다른 스페이스에 영향을 주지 않음 |
| **Sync 모델 분리** | Pydantic(`ConfluencePageData`)과 SQLAlchemy(`ConfluencePage`) 모델 역할이 명확히 분리 |
| **설정 확장** | `SYNC_INTERVAL_HOURS` 환경 변수로 동기화 주기 설정 가능 |

---

## 설계 문서 대비 체크리스트

| 개발 프로세스 항목 | 구현 상태 | 비고 |
|-------------------|-----------|------|
| T7: Confluence REST API v2 클라이언트 | 완료 | httpx 비동기, Basic Auth |
| T7: 스페이스/페이지 목록/본문 조회 | 완료 | `get_spaces`, `get_pages_in_space`, `get_page_body` |
| T7: content_hash 변경 감지 | 완료 | SHA-256 |
| T7: 페이지 메타데이터 PostgreSQL 저장 | 완료 | scheduler.py의 sync_space에서 upsert |
| T8: BeautifulSoup4 HTML 파싱 | 완료 | 헤딩/테이블/코드블록/매크로 처리 |
| T8: 구조 인식 청킹 | 완료 | 헤딩 경계 분할, breadcrumb 추적 |
| T8: 청크 크기 제어 (512~1024) | 완료 | 분할(RecursiveCharacterTextSplitter) + 병합 |
| T8: Chunk 데이터 모델 | 완료 | dataclass, 메타데이터 포함 |
| T9: AsyncIOScheduler | 완료 | 주기적 잡, SYNC_INTERVAL_HOURS 설정 |
| T9: 수동 트리거 | 완료 | `trigger_sync()` 함수 |
| T9: 동기화 이력 PostgreSQL 기록 | 완료 | SyncHistory 모델 활용 |

---

## 후속 조치

- **Phase 4 진행 전 권장**: H-1(미사용 import 정리) — dead import가 혼란 유발
- **Phase 4 진행 전 권장**: H-2(DB 세션 패턴) — Phase 4 임베딩 파이프라인에서도 스케줄러 세션을 사용할 가능성 높음
- **성능 개선 시**: H-3(배치 commit) + M-2(라벨 N+1) — 대규모 스페이스에서 동기화 시간에 직접 영향
- **안정성 개선 시**: M-3(API retry) — Confluence API 가용성에 의존
- **즉시**: M-4(`.env.example` 업데이트) — 설정 문서화

---

## 수정 이력

| 항목 | 상태 | 조치 내용 |
|------|------|-----------|
| H-1 | 수정완료 | scheduler.py에서 미사용 import 제거 (`chunk_confluence_html`, `compute_content_hash`, `PageMetadata`) |
| H-2 | 수정완료 | database.py에 `get_session_ctx()` context manager 추가, scheduler.py에서 사용 |
| H-3 | 부분수정 | 변경 없는 페이지의 불필요한 commit 제거. 변경 페이지의 per-commit은 설계 의도(증분 처리/중단 내성) |
| M-1 | 수정완료 | confluence_client.py에서 미사용 `urllib.parse` import 제거 |
| M-2 | 보류 | N+1 라벨 조회 — TODO 주석 추가, 향후 asyncio.gather + Semaphore로 최적화 예정 |
| M-3 | 수정완료 | httpx에 `AsyncHTTPTransport(retries=3)` 추가 |
| M-4 | 수정완료 | `.env.example`에 `SYNC_INTERVAL_HOURS=6` 추가 |
| L-1 | 현행유지 | breadcrumb 병합 동작 의도 주석 추가 |
| L-2 | 수정완료 | `_Section.is_empty`를 `len(self.parts) == 0`으로 단순화 |
| L-3 | 수정완료 | except 블록 내 commit을 try/except로 감싸 이중 실패 방지 |
