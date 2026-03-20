# Phase 2 코드 리뷰

## 리뷰 정보

- **리뷰 일시**: 2026-02-27
- **리뷰 대상 커밋**: `b29a5ab` (Phase 2: 데이터 레이어 구축)
- **리뷰 범위**: T4(PostgreSQL), T5(ChromaDB), T6(Neo4j), lifespan 통합
- **변경 파일**: 14개 파일, +523줄

---

## 리뷰 결과 요약

| 심각도 | 건수 | 핵심 |
|--------|------|------|
| **Critical** | 0 | — |
| **High** | 2 | DB URL 구성 함수 중복, PostgreSQL 비밀번호 URL 인코딩 미처리 |
| **Medium** | 3 | Neo4j get_session 네이밍 충돌, lifespan 내 import, 마이그레이션 updated_at 트리거 누락 |
| **Low** | 3 | ChromaDB typing 스타일, Alembic revision ID 형식, lifespan 로그 순서 |

---

## High

### H-1. DB URL 구성 함수 중복

- **파일**: `backend/app/core/database.py:15-20`, `backend/alembic/env.py:18-23`
- **내용**: PostgreSQL 접속 URL을 구성하는 로직이 `database.py`의 `_build_database_url()`과 `alembic/env.py`의 `get_url()`에 동일하게 존재한다. 향후 접속 정보 변경(예: SSL 파라미터 추가) 시 두 곳을 모두 수정해야 하며, 하나만 수정하면 마이그레이션과 런타임이 다른 DB에 접속할 위험이 있다.
- **수정 방안**: `database.py`의 함수를 public으로 변경하고 `alembic/env.py`에서 재사용한다.

```python
# database.py
def build_database_url() -> str:  # _가 아닌 public
    ...

# alembic/env.py
from app.core.database import build_database_url

def get_url() -> str:
    return build_database_url()
```

### H-2. PostgreSQL 비밀번호 URL 인코딩 미처리

- **파일**: `backend/app/core/database.py:17-19`, `backend/alembic/env.py:20-22`
- **내용**: 비밀번호에 `@`, `/`, `%` 등 URL 특수문자가 포함되면 연결 문자열이 깨진다. 현재 `.env.example`의 기본값(`ragbase-password`)에는 문제가 없지만, 실제 운영 환경에서는 특수문자가 포함될 가능성이 높다.
- **수정 방안**: `urllib.parse.quote_plus`로 인코딩한다.

```python
from urllib.parse import quote_plus

def build_database_url() -> str:
    settings = get_settings()
    return (
        f"postgresql+asyncpg://{quote_plus(settings.POSTGRES_USER)}:{quote_plus(settings.POSTGRES_PASSWORD)}"
        f"@{settings.POSTGRES_HOST}:{settings.POSTGRES_PORT}/{settings.POSTGRES_DB}"
    )
```

---

## Medium

### M-1. Neo4j `get_session()`과 Database `get_session()` 네이밍 충돌

- **파일**: `backend/app/core/neo4j.py:26`, `backend/app/core/database.py:39`
- **내용**: 두 모듈 모두 `get_session()`이라는 함수명을 사용한다. 같은 파일에서 두 모듈을 함께 import할 때 혼란이 발생한다.

```python
from app.core.database import get_session   # PostgreSQL
from app.core.neo4j import get_session      # Neo4j — 충돌!
```

- **수정 방안**: Neo4j 쪽을 `get_neo4j_session()`으로 변경하거나, 모듈 import 규칙을 정한다.

### M-2. lifespan 내부 import

- **파일**: `backend/app/main.py:12-14` (lifespan 함수 내부)
- **내용**: `init_engine`, `init_chroma`, `init_driver` 등의 import가 lifespan 함수 내부에 위치한다. 순환 import 회피를 위한 의도적 선택으로 보이나, 현재 구조에서는 순환 의존이 발생하지 않는다. (`main.py` → `core/*` → `config.py`로 단방향)
- **수정 방안**: 순환 import가 실제로 없다면 모듈 최상단으로 이동하여 가독성을 높인다. 만약 향후 순환 가능성이 있다면 현재 방식을 유지하되 주석으로 이유를 명시한다.

### M-3. 마이그레이션에서 `updated_at` 자동 갱신 누락

- **파일**: `backend/alembic/versions/0001_initial_schema.py:43-44`
- **내용**: `confluence_pages` 테이블의 `updated_at` 컬럼에 `server_default=sa.func.now()`는 있지만, 모델(`document.py:32`)에 정의된 `onupdate=func.now()`가 마이그레이션에 반영되지 않았다. SQLAlchemy의 `onupdate`는 ORM 수준에서만 동작하고, 직접 SQL로 UPDATE하면 `updated_at`이 갱신되지 않는다.
- **수정 방안**: 두 가지 접근 중 선택한다.
  - **방안 A** (권장): 현재 상태 유지. 모든 UPDATE가 ORM을 통해 이루어진다면 문제없다. 이 경우 의도를 주석으로 명시한다.
  - **방안 B**: PostgreSQL 트리거로 DB 수준에서 자동 갱신을 보장한다.

```sql
-- 방안 B: 마이그레이션에 트리거 추가
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_updated_at
BEFORE UPDATE ON confluence_pages
FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

---

## Low

### L-1. ChromaDB 모듈 typing 스타일 혼재

- **파일**: `backend/app/core/chroma.py:1`
- **내용**: `from typing import Optional`을 사용하여 `Optional[HttpClient]`로 표기하고 있으나, 같은 프로젝트의 다른 파일들(`database.py`, `neo4j.py`)은 Python 3.10+ 문법인 `type | None`을 사용한다.
- **수정 방안**: `_client: HttpClient | None = None`으로 통일한다.

### L-2. Alembic revision ID가 수동 번호

- **파일**: `backend/alembic/versions/0001_initial_schema.py:15`
- **내용**: `revision: str = "0001"`로 수동 번호를 사용하고 있다. Alembic의 기본 동작은 랜덤 해시 ID 생성이다. 수동 번호는 가독성은 좋지만, 여러 브랜치에서 동시에 마이그레이션을 작성하면 번호 충돌이 발생할 수 있다.
- **수정 방안**: 현재 단일 브랜치 개발이므로 문제없다. 다만 팀 규모가 커지면 Alembic 기본 해시 방식으로 전환을 고려한다.

### L-3. lifespan 로그 메시지 위치

- **파일**: `backend/app/main.py:16, 23`
- **내용**: "Application startup" 로그가 실제 초기화 코드 이전에 출력되고, "Application shutdown" 로그가 리소스 해제 이후에 출력된다. 초기화 중 에러가 발생하면 "startup" 로그만 남고 어떤 리소스가 초기화에 실패했는지 파악하기 어렵다.
- **수정 방안**: 각 초기화/종료 단계별로 개별 로그를 추가하거나, 최소한 로그 순서를 조정한다.

```python
async def lifespan(app: FastAPI):
    logger.info("Application startup: initializing resources")
    await init_engine()
    init_chroma()
    await init_driver()
    await init_schema()
    logger.info("Application startup: all resources initialized")  # 추가
    yield
    logger.info("Application shutdown: releasing resources")  # 해제 전으로 이동
    await close_driver()
    close_chroma()
    await dispose_engine()
    logger.info("Application shutdown: complete")
```

---

## 양호한 점

| 항목 | 평가 |
|------|------|
| **설계 문서 정합성** | T4(PostgreSQL), T5(ChromaDB), T6(Neo4j) 모두 설계 문서의 생성 파일 목록과 일치 |
| **SQLAlchemy 모델 품질** | `Mapped[]` + `mapped_column()` 현대적 문법 사용, `timezone=True` 일관 적용, JSONB 활용 |
| **비동기 일관성** | PostgreSQL(`asyncpg`), Neo4j(`AsyncGraphDatabase`) 모두 비동기 드라이버 사용 |
| **Neo4j 스키마 설계** | 4개 unique constraint + 3개 index, `IF NOT EXISTS`로 멱등성 보장, 관계 유형 주석 명시 |
| **ChromaDB 설정** | `cosine` similarity, `get_or_create_collection`으로 멱등성 보장, 메타데이터 스키마 주석 |
| **Alembic 마이그레이션** | downgrade에서 enum type까지 정리(`DROP TYPE IF EXISTS sync_status`), 인덱스 순서 올바름 |
| **lifespan 통합** | 3개 DB의 초기화/종료를 한 곳에서 관리, 시작 순서(engine → chroma → neo4j)와 종료 역순 |
| **pool_pre_ping** | SQLAlchemy 엔진에 `pool_pre_ping=True` 설정으로 유휴 커넥션 자동 검증 |
| **expire_on_commit=False** | 비동기 세션에서 커밋 후 속성 접근 시 lazy load 문제 방지 |

---

## 설계 문서 대비 체크리스트

| 개발 프로세스 항목 | 구현 상태 | 비고 |
|-------------------|-----------|------|
| T4: SQLAlchemy 모델 (문서, 동기화, 질문 로그) | 완료 | 3개 모델 + Base |
| T4: Alembic 마이그레이션 설정 | 완료 | 비동기 마이그레이션 지원 |
| T4: 비동기 DB 접근 (asyncpg) | 완료 | pool_pre_ping, expire_on_commit=False |
| T4: 문서 테이블 필드 (page_id, space_key, title, url, last_synced, content_hash) | 완료 | 설계 명세 + parent_page_id, labels, author 추가 |
| T5: ChromaDB HTTP 클라이언트 | 완료 | 모듈 레벨 싱글톤 |
| T5: 컬렉션명 `confluence_chunks` | 완료 | cosine similarity 설정 |
| T6: Neo4j 비동기 드라이버 | 완료 | AsyncGraphDatabase |
| T6: 노드 라벨 (Page, Chunk, Space, Label) | 완료 | unique constraint + index |
| T6: 스키마 초기화 스크립트 | 완료 | .cypher 파일 분리, 세미콜론 파싱 |

---

## 후속 조치

- **Phase 3 진행 전 권장**: H-1(DB URL 중복) 수정 — Phase 3에서 DB 접속 설정 변경 가능성 있음
- **가능한 빨리**: H-2(URL 인코딩) — `.env`에 특수문자 비밀번호 사용 시 즉시 문제 발생
- **Phase 5 전까지**: M-1(네이밍 충돌) — API 라우터에서 두 세션을 함께 사용할 가능성 높음
- **언제든**: L-1~L-3 정리

---

## 수정 이력

| 항목 | 상태 | 조치 내용 |
|------|------|-----------|
| H-1 | 수정완료 | `_build_database_url` → `build_database_url` public 노출, `alembic/env.py`에서 재사용 |
| H-2 | 수정완료 | `urllib.parse.quote_plus`로 user/password URL 인코딩 (H-1과 동시 수정) |
| M-1 | 수정완료 | `neo4j.py`의 `get_session()` → `get_neo4j_session()` 변경 |
| M-2 | 현행유지 | lifespan 내부 import 유지, 순환 import 방어 의도 주석 추가 |
| M-3 | 현행유지 | ORM 전용 `onupdate` 의도 주석 추가 (`document.py`) |
| L-1 | 수정완료 | `Optional[HttpClient]` → `HttpClient \| None` + `from __future__ import annotations` |
| L-2 | 현행유지 | 단일 브랜치 개발이므로 수동 revision ID 유지 |
| L-3 | 수정완료 | 초기화 완료/종료 시작 로그 추가, 순서 조정 |
