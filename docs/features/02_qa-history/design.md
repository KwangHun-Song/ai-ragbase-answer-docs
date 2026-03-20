# 질문/답변 히스토리 탭 — 설계 문서

## 아키텍처

```
[프론트엔드] HistoryTab
  → GET /api/history?limit=50
  → [백엔드] history.py router
      → QuestionLog 테이블 조회 (최신순)
  → HistoryItem × N (목록 렌더링)
    → 클릭 시 인라인 확장 (answer + sources)
```

---

## 백엔드 설계

### 기존 모델 확인: `backend/app/models/question_log.py`

`ask.py`에서 이미 `QuestionLog` 모델을 사용하고 있다:
```python
log = QuestionLog(
    question=question,
    answer=answer,
    sources=sources,
    processing_time_ms=elapsed_ms,
)
```

**`created_at` 필드 검증 완료**: `QuestionLog` 모델에 `created_at` 필드가 이미 존재한다. `DateTime(timezone=True)`, `server_default=func.now()`, `nullable=False`로 선언되어 있어 UTC 기준으로 자동 기록된다. **Alembic 마이그레이션 불필요.**

### API 엔드포인트: `backend/app/api/history.py` (신규)

```python
from fastapi import APIRouter, Query
from sqlalchemy import select, desc

router = APIRouter()

@router.get("/api/history")
async def get_history(limit: int = Query(default=50, le=200)):
    """최근 질문/답변 목록을 최신순으로 반환한다."""
    async with get_session_ctx() as session:
        result = await session.execute(
            select(QuestionLog)
            .order_by(desc(QuestionLog.created_at))
            .limit(limit)
        )
        logs = result.scalars().all()

    return {
        "items": [
            {
                "id": log.id,
                "question": log.question,
                "answer": log.answer,
                "sources": log.sources or [],  # JSONB 타입 → SQLAlchemy가 Python list로 자동 변환
                "processing_time_ms": log.processing_time_ms,
                "created_at": log.created_at.isoformat() if log.created_at else None,
            }
            for log in logs
        ]
    }
```

### main.py — 라우터 등록

```python
from app.api.history import router as history_router
app.include_router(history_router)
```

---

## 프론트엔드 설계

### api.ts — getHistory() 추가

```typescript
export interface HistoryItem {
  id: number;
  question: string;
  answer: string;
  sources: Source[];
  processing_time_ms: number | null;
  created_at: string | null;
}

export interface HistoryResponse {
  items: HistoryItem[];
}

export async function getHistory(limit = 50): Promise<HistoryResponse> {
  const response = await fetch(`${API_BASE_URL}/api/history?limit=${limit}`);
  if (!response.ok) {
    throw new Error(`히스토리 조회 실패 (${response.status})`);
  }
  return response.json();
}
```

### HistoryItem.tsx — 항목 컴포넌트

확장/축소 가능한 아코디언 형태:

```
┌─────────────────────────────────────────────────┐
│ 2026-03-06 14:23  ⏱ 45초                    [▼] │
│ 육아휴직 신청 방법과 기간을 알려줘              │
├─────────────────────────────────────────────────┤ ← 클릭 시 확장
│ [답변]                                          │
│ 육아휴직은 만 8세 이하 또는...                  │
│ (마크다운 렌더링)                               │
│                                                 │
│ [출처]                                          │
│ • 취업규칙 — 육아휴직 관련 조항 ...             │
└─────────────────────────────────────────────────┘
```

```typescript
interface HistoryItemProps {
  item: HistoryItem;
}

export default function HistoryItemComponent({ item }: HistoryItemProps) {
  const [expanded, setExpanded] = useState(false);

  const formattedTime = item.created_at
    ? new Date(item.created_at).toLocaleString("ko-KR")
    : "";
  const elapsedSec = item.processing_time_ms != null
    ? Math.round(item.processing_time_ms / 1000)
    : null;

  return (
    <div className="rounded-xl bg-white border border-gray-200 shadow-sm overflow-hidden">
      {/* 헤더 (항상 표시) */}
      <button
        onClick={() => setExpanded(!expanded)}
        className="w-full text-left p-4 flex items-start justify-between hover:bg-gray-50"
      >
        <div>
          <p className="text-xs text-gray-400 mb-1">
            {formattedTime}
            {elapsedSec !== null && <span className="ml-2">⏱ {elapsedSec}초</span>}
          </p>
          <p className="text-sm font-medium text-gray-900 line-clamp-2">
            {item.question}
          </p>
        </div>
        <span className="text-gray-400 ml-4">{expanded ? "▲" : "▼"}</span>
      </button>

      {/* 확장 영역 */}
      {expanded && (
        <div className="border-t border-gray-100 p-4 space-y-4">
          <div>
            <h3 className="text-xs font-semibold text-gray-500 uppercase mb-2">답변</h3>
            <div className="prose prose-sm prose-gray max-w-none">
              <ReactMarkdown>{item.answer}</ReactMarkdown>
            </div>
          </div>
          {item.sources.length > 0 && (
            <div>
              <h3 className="text-xs font-semibold text-gray-500 uppercase mb-2">출처</h3>
              <SourceList sources={item.sources} />
            </div>
          )}
        </div>
      )}
    </div>
  );
}
```

### HistoryTab.tsx — 목록 컴포넌트

```typescript
export default function HistoryTab() {
  const [items, setItems] = useState<HistoryItem[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    getHistory()
      .then((data) => setItems(data.items))
      .catch((e) => setError(e.message))
      .finally(() => setLoading(false));
  }, []);

  if (loading) return <div className="text-center py-8 text-gray-400">불러오는 중...</div>;
  if (error) return <div className="text-red-500">{error}</div>;
  if (items.length === 0) return (
    <div className="text-center py-8 text-gray-400">아직 질문 기록이 없습니다.</div>
  );

  return (
    <div className="space-y-3">
      {items.map((item) => (
        <HistoryItemComponent key={item.id} item={item} />
      ))}
    </div>
  );
}
```

### page.tsx — 탭 UI

```typescript
type Tab = "ask" | "history";
const [activeTab, setActiveTab] = useState<Tab>("ask");

// 탭 헤더
<div className="flex border-b border-gray-200 mb-6">
  <button
    onClick={() => setActiveTab("ask")}
    className={`px-4 py-2 text-sm font-medium ${
      activeTab === "ask"
        ? "border-b-2 border-blue-600 text-blue-600"
        : "text-gray-500 hover:text-gray-700"
    }`}
  >
    질문하기
  </button>
  <button
    onClick={() => setActiveTab("history")}
    className={`px-4 py-2 text-sm font-medium ${
      activeTab === "history"
        ? "border-b-2 border-blue-600 text-blue-600"
        : "text-gray-500 hover:text-gray-700"
    }`}
  >
    히스토리
  </button>
</div>

{activeTab === "ask" && (/* 기존 UI */)}
{activeTab === "history" && <HistoryTab />}
```

---

## 디렉토리 구조 변경

```
frontend/src/
  components/
    HistoryTab.tsx      # 신규
    HistoryItem.tsx     # 신규
  lib/
    api.ts              # 수정: getHistory() 추가
  app/
    page.tsx            # 수정: 탭 UI 추가

backend/app/
  api/
    history.py          # 신규
  main.py               # 수정: history router 등록
```

---

## 알려진 제한사항

| 항목 | 내용 |
|------|------|
| 히스토리 탭 전환 시 매번 API 호출 | `{activeTab === "history" && <HistoryTab />}` 조건부 렌더링으로 마운트/언마운트. `useEffect([])` 의존성으로 마운트마다 재조회됨. 최대 50건이므로 성능 문제 없음 |
| payload 크기 | 50건 × 전체 answer 텍스트 = 최대 ~250KB. 현재는 전체 answer 포함. 향후 응답 느릴 경우 `answer_preview` (첫 200자) 필드로 교체 + 개별 상세 조회 엔드포인트 추가 검토 |
| 실시간 갱신 없음 | 탭 전환 시점의 스냅샷만 표시. 현재 탭에서 새 질문 후 히스토리 탭 전환 시 반영됨 |
| 접근 제어 | `GET /api/history`는 모든 사용자의 Q&A 기록을 반환. 내부 운영 도구로 인증 없이 허용 (다른 API 엔드포인트와 동일 정책) |
| 날짜 표시 timezone | 서버는 UTC로 저장, 클라이언트 `toLocaleString("ko-KR")`은 브라우저 로컬 timezone 기준 표시. 사내 단일 timezone 환경이므로 혼란 없음 |
| QuestionLog created_at 필드 | 검증 완료. 마이그레이션 불필요 (위 모델 확인 섹션 참조) |
