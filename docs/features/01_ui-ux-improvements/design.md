# UI/UX 개선 — 설계 문서

## 변경 파일 목록

| 파일 | 변경 유형 | 변경 내용 |
|------|-----------|-----------|
| `backend/app/api/ask.py` | 수정 | `_split_into_chunks()` 단락 기반으로 변경 |
| `frontend/src/components/QuestionForm.tsx` | 수정 | Enter 제출, Shift+Enter 줄바꿈, 플레이스홀더 수정, setQuestion("") 제거 |
| `frontend/src/app/page.tsx` | 수정 | 토큰 조합 로직 수정 |

---

## 상세 설계

### 1. ask.py — _split_into_chunks 단락 기반 변경

마크다운 렌더링 실패의 직접 원인이다. 문장 경계 분할을 단락 경계 분할로 교체한다.

**변경 전**
```python
def _split_into_chunks(text: str, chunk_size: int = 80) -> list[str]:
    """Split text into sentence-aware chunks for simulated streaming."""
    sentences = re.split(r"(?<=[.!?])\s+", text.strip())
    chunks: list[str] = []
    current = ""
    for sentence in sentences:
        if len(current) + len(sentence) + 1 <= chunk_size:
            current = (current + " " + sentence).strip()
        else:
            if current:
                chunks.append(current)
            current = sentence
    if current:
        chunks.append(current)
    return chunks or [text]
```

**변경 후**
```python
def _split_into_paragraphs(text: str) -> list[str]:
    """답변을 마크다운 단락(\n\n) 경계로 분할한다.

    문장 경계 분할은 \n\n, ---, 목록 등 마크다운 구조를 파괴한다.
    단락 단위로 분할하면 각 단락이 완전한 마크다운 블록을 유지한다.
    """
    paragraphs = [p for p in text.split("\n\n") if p.strip()]
    return paragraphs or [text]
```

호출부도 함께 변경:
```python
# 변경 전
chunks = _split_into_chunks(answer)
for chunk in chunks:
    yield {"event": "token", "data": json.dumps({"content": chunk})}

# 변경 후
paragraphs = _split_into_paragraphs(answer)
for i, para in enumerate(paragraphs):
    content = para if i == 0 else "\n\n" + para  # 구분자 복원
    yield {"event": "token", "data": json.dumps({"content": content})}
```

> **참고**: `pipeline-progress-streaming` 피처 적용 후 Generator `stream=True`로 전환되면
> `_split_into_paragraphs`도 제거하고 실제 토큰 스트리밍으로 대체한다.

---

### 2. page.tsx — 토큰 조합 로직 수정

단락 구분자가 이미 토큰에 포함되므로 추가 공백 삽입 없이 그대로 이어붙인다.

**변경 전**
```tsx
onToken: (token) => setAnswer((prev) => prev + (prev ? " " : "") + token),
```

**변경 후**
```tsx
onToken: (token) => setAnswer((prev) => prev + token),
```

---

### 3. QuestionForm.tsx — Enter 제출 / Shift+Enter 줄바꿈

**변경 전**
```tsx
const handleKeyDown = (e: KeyboardEvent<HTMLTextAreaElement>) => {
  if (e.key === "Enter" && (e.ctrlKey || e.metaKey)) {
    e.preventDefault();
    handleSubmit();
  }
};

placeholder="... (Ctrl+Enter로 전송)"
<p className="text-xs text-gray-400">Ctrl+Enter로 전송</p>
```

**변경 후**
```tsx
const handleKeyDown = (e: React.KeyboardEvent<HTMLTextAreaElement>) => {
  if (e.key === "Enter" && !e.shiftKey && !e.nativeEvent.isComposing) {
    e.preventDefault();
    handleSubmit();
  }
  // Shift+Enter: e.preventDefault() 없음 → 브라우저 기본 줄바꿈 동작
  // e.nativeEvent.isComposing: 한국어/일본어 등 IME 조합 중 Enter 시 제출 방지
};

placeholder="... (Enter로 전송, Shift+Enter로 줄바꿈)"
<p className="text-xs text-gray-400">Enter로 전송 · Shift+Enter로 줄바꿈</p>
```

---

### 4. QuestionForm.tsx — 제출 후 입력창 유지

**변경 전**
```tsx
const handleSubmit = () => {
  const trimmed = question.trim();
  if (!trimmed || isLoading) return;
  onSubmit(trimmed);
  setQuestion("");  // ← 제거
};
```

**변경 후**
```tsx
const handleSubmit = () => {
  const trimmed = question.trim();
  if (!trimmed || isLoading) return;
  onSubmit(trimmed);
  // setQuestion("") 제거 — 입력창 내용 유지
};
```

> **로딩 중 입력창 상태**: textarea를 `disabled` 처리하지 않는다. 사용자가 로딩 중 내용을 수정할 수 있으나, `isLoading` 체크로 제출은 막힌다. disabled 처리 시 UX가 딱딱해지므로 편집 허용, 제출만 차단하는 방식을 채택한다.

---

## 마크다운 렌더링 변경 전후 비교

**변경 전 (문장 분할 + 공백 조합)**
```
## 라인 포코포코 광고 수익 추이 제공된 컨텍스트 기준으로 **광고 매출** 추이는 아래와 같습니다. --- 1) 2020년 6~12월 (월별) 2020.06: **$366,838.20**
```
→ 평문으로 렌더링됨

**변경 후 (단락 분할 + \n\n 복원)**
```
## 라인 포코포코 광고 수익 추이

제공된 컨텍스트 기준으로 **광고 매출** 추이는 아래와 같습니다.

---

1) 2020년 6~12월 (월별)
2020.06: **$366,838.20**
```
→ 제목, 단락 구분, 수평선, 볼드 모두 정상 렌더링

---

## E2E 테스트 수정 사항

`frontend/tests/` 또는 `e2e/` 디렉토리의 기존 테스트 중 아래 항목을 수정한다:

1. **Enter 키 제출 테스트**: `page.keyboard.press("Control+Enter")` → `page.keyboard.press("Enter")`
2. **제출 후 입력창 비움 검증**: `expect(input).toHaveValue("")` → `expect(input).toHaveValue(question)` 또는 해당 검증 제거

---

## 알려진 트레이드오프

| 항목 | 내용 |
|------|------|
| Enter 실수 제출 | Enter를 누르면 즉시 전송됨. `isLoading` 중에는 무시되므로 중복 전송 없음 |
| 단락 분할 한계 | LLM이 단일 단락에 모든 내용을 작성하면 한 번에 전송됨. 시각적 스트리밍 효과 감소 |
| pipeline-progress-streaming과의 관계 | 해당 피처 적용 후 `_split_into_paragraphs`는 제거되고 실제 스트리밍으로 대체 가능 |
