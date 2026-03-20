# UI/UX 개선 — 컨셉/설계 리뷰

---

## 총평

세 가지 개선 항목 모두 범위가 명확하고 변경 크기가 작다. 단락 기반 분할로 마크다운 구조를 보존하는 방법 A는 즉각 적용 가능한 합리적 선택이다. 단, 한국어 IME 입력 중 Enter 처리 문제가 누락됐으며, `pipeline-progress-streaming` 피처와의 구현 순서를 명시해야 충돌을 방지할 수 있다.

---

## 이슈 목록

### [H] 고심도

#### H-1. 한국어 IME 입력 중 Enter 제출 문제

**설계 문서 102~108번 줄**:
```typescript
const handleKeyDown = (e: KeyboardEvent<HTMLTextAreaElement>) => {
  if (e.key === "Enter" && !e.shiftKey) {
    e.preventDefault();
    handleSubmit();
  }
};
```

한국어, 일본어 등 IME를 사용하는 언어 입력 중 Enter를 누르면 두 가지 이벤트가 발생한다:
1. IME 조합 완료 (받침 확정 등)
2. `keydown` 이벤트

현재 구현은 IME 조합 중인지 여부를 확인하지 않아, 한국어 입력 도중 받침을 확정하기 위해 Enter를 누르면 의도치 않게 제출이 발생한다. 기존 Ctrl+Enter 방식은 이 문제가 없었다.

**수정 방향**: `isComposing` 체크를 추가한다:
```typescript
const handleKeyDown = (e: React.KeyboardEvent<HTMLTextAreaElement>) => {
  if (e.key === "Enter" && !e.shiftKey && !e.nativeEvent.isComposing) {
    e.preventDefault();
    handleSubmit();
  }
};
```

---

### [M] 중간

#### M-1. `pipeline-progress-streaming`과의 구현 순서 충돌 위험

**컨셉 문서**: "방법 B(실제 토큰 스트리밍)는 `pipeline-progress-streaming` 피처에서 처리한다."

두 피처 모두 `ask.py`를 수정한다:
- `ui-ux-improvements`: `_split_into_chunks` → `_split_into_paragraphs`로 교체
- `pipeline-progress-streaming`: `_split_into_paragraphs` 완전 제거 후 실제 스트리밍으로 대체

병렬 구현 시 `ask.py` 충돌이 발생하며, 순서가 반대로 구현되면 불필요한 코드가 생긴다. 또한 `page.tsx`의 토큰 조합 로직도 두 피처가 각각 수정한다.

**수정 방향**: 문서에 구현 순서를 명시한다. `pipeline-progress-streaming`을 먼저 구현하면 `ui-ux-improvements`의 마크다운 수정(방법 A)이 불필요해진다. 또는 두 피처를 하나로 통합한다.

---

#### M-2. 제출 후 입력창 유지 시 로딩 중 수정 가능 여부 미명시

입력창에 이전 질문이 남아 있는 상태에서 로딩 중(`isLoading=true`)에 사용자가 내용을 수정할 수 있는지 설계에서 명시되지 않았다. `isLoading` 중 textarea를 `disabled`로 처리하지 않으면 사용자가 로딩 중 내용을 수정하고 다시 Enter를 눌렀을 때의 동작이 불분명하다(`isLoading` 체크로 제출은 막히지만 내용은 변경됨).

**수정 방향**: 설계 문서에 로딩 중 textarea 상태(`disabled` 또는 편집 가능)를 명시한다.

---

### [L] 경미

#### L-1. `_split_into_paragraphs` 첫 단락 처리 방식

**설계 문서 58~62번 줄**:
```python
paragraphs = _split_into_paragraphs(answer)
for i, para in enumerate(paragraphs):
    content = para if i == 0 else "\n\n" + para  # 구분자 복원
    yield {"event": "token", "data": json.dumps({"content": content})}
```

단락 구분자 복원 방식(`i == 0`이면 그대로, 이후는 `"\n\n" + para`)은 올바르다. 단, LLM 응답이 `\n\n`으로 시작하는 경우(예: 빈 줄로 시작하는 응답) `p.strip()`으로 필터링되어 선행 공백이 제거된다. 대부분의 경우 문제없으나, 의도적 선행 공백 보존이 필요한 경우를 위해 동작을 문서에 명시하면 좋다.

---

#### L-2. E2E 테스트 수정 범위 구체화 필요

**설계 문서**: "Enter 키 제출 테스트: `page.keyboard.press("Control+Enter")` → `page.keyboard.press("Enter")`"

E2E 테스트에서 실제 한국어 IME 시나리오는 Playwright에서 테스트하기 어렵다. IME 관련 이슈(H-1)가 수정되면 `isComposing` 모킹이나 영문 입력으로 테스트 범위를 명시해야 한다.

---

## 잘 된 점

- 세 가지 개선이 독립적이어서 각각 단독으로 배포/롤백 가능
- `_split_into_paragraphs` 네이밍이 `_split_into_chunks`보다 의도를 명확히 전달
- 변경 전후 마크다운 렌더링 비교 예시가 문제와 해결책을 직관적으로 보여줌
- `pipeline-progress-streaming` 피처와의 관계를 컨셉/설계 모두에서 언급하여 연관성 인지
- E2E 테스트 수정 항목을 설계 문서에 명시하여 QA 누락 방지
