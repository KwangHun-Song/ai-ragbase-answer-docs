# UI/UX 개선 — 피처 컨셉

## 개요

사용자 경험을 저해하는 세 가지 소규모 프론트엔드 문제를 한 번에 개선한다.
마크다운 렌더링 문제는 프론트엔드뿐 아니라 백엔드 텍스트 분할 방식까지 함께 수정해야 한다.

---

## 개선 항목

### 1. 키보드 단축키 변경 (Enter 제출 / Shift+Enter 줄바꿈)

**현재 동작**: Ctrl+Enter로 제출, Enter는 줄바꿈
**변경 후**: Enter로 제출, Shift+Enter로 줄바꿈

대부분의 채팅 UI(Slack, ChatGPT 등)가 Enter 제출 방식을 사용하므로 사용자 기대와 일치시킨다.
멀티라인 입력이 필요한 경우 Shift+Enter로 줄바꿈 가능하다.

---

### 2. 마크다운 렌더링 수정

**현재 상태**: 스크린샷과 같이 답변이 완전한 평문으로 표시된다.
`ReactMarkdown`과 `prose` CSS는 이미 적용되어 있으나 실제로 작동하지 않는다.

**근본 원인 분석**:

현재 백엔드 `ask.py`의 `_split_into_chunks()`가 답변을 문장 경계(`.!?`)로 분리한 뒤
프론트엔드에서 `" "` 공백을 삽입하며 이어붙인다.

이 과정에서 마크다운 구조가 완전히 파괴된다:

```
[LLM이 생성한 원본 답변]
## 라인 포코포코 광고 수익 추이

제공된 컨텍스트 기준으로 **광고 매출** 추이는 아래와 같습니다.

---

1) 2020년 6~12월 (월별)
2020.06: **$366,838.20**

[sentence 분할 + 공백 조합 후]
## 라인 포코포코 광고 수익 추이 제공된 컨텍스트 기준으로 **광고 매출** 추이는 아래와 같습니다. --- 1) 2020년 6~12월 (월별) 2020.06: **$366,838.20**
```

- `\n\n` 단락 구분 → 공백으로 대체 → 단락 없이 이어짐
- `---` 수평선 → 텍스트 인라인 삽입 → 수평선 아닌 평문으로 렌더링
- 목록, 제목(`##`) → 줄바꿈 없이 이어짐 → 구조 손실

**수정 방향**:

두 가지 방법이 있으며, 이 피처에서는 즉시 적용 가능한 방법 A를 사용한다.
방법 B(실제 토큰 스트리밍)는 `pipeline-progress-streaming` 피처에서 처리한다.

**방법 A (이 피처)**: `_split_into_chunks()`의 분할 기준을 문장 → 단락(`\n\n`)으로 변경
```python
# 변경 전: 문장 경계(.!?) 분할
sentences = re.split(r"(?<=[.!?])\s+", text.strip())

# 변경 후: 단락 경계(\n\n) 분할 — 마크다운 단락 구조 보존
paragraphs = [p.strip() for p in text.split("\n\n") if p.strip()]
# 각 paragraph를 그대로 token 이벤트로 전송 (공백 미삽입)
```

프론트엔드 토큰 조합도 수정:
```typescript
// 변경 전: 공백 삽입
onToken: (token) => setAnswer((prev) => prev + (prev ? " " : "") + token)

// 변경 후: 그대로 이어붙임 (단락 구분자는 백엔드 호출부에서 복원되어 토큰에 포함됨)
onToken: (token) => setAnswer((prev) => prev + token)
```

**방법 B (pipeline-progress-streaming 피처)**: Generator `stream=True` 실제 토큰 스트리밍으로
`_split_into_chunks()` 완전 제거. 이때 프론트엔드는 `prev + token`으로 단순 이어붙임.

---

### 3. 제출 후 입력창 내용 유지

**현재 동작**: 제출 버튼 클릭 시 `setQuestion("")`으로 입력창이 비워짐
**변경 후**: 제출 후에도 입력창에 질문이 남아 있음

사용자가 질문을 수정하거나 유사한 질문을 다시 보낼 때 다시 타이핑할 필요가 없어진다.

---

## 비기능 요구사항

- 기존 E2E 테스트 수정 필요 (Enter 키 동작, 입력창 내용 유지 검증)
- 마크다운 수정은 백엔드(`ask.py`) + 프론트엔드(`page.tsx`) 동시 변경 필요
- `pipeline-progress-streaming` 피처 적용 후 방법 A의 단락 분할도 실제 스트리밍으로 교체 가능

---

## 범위

### 포함
- `QuestionForm.tsx`: Enter/Shift+Enter 단축키, 플레이스홀더 텍스트 업데이트
- `page.tsx`: 토큰 조합 로직 수정, `setQuestion("")` 제거
- `ask.py`: `_split_into_chunks()` 분할 기준을 단락(`\n\n`) 기반으로 변경

### 제외
- 마크다운 라이브러리 교체 (이미 `react-markdown` 적용됨)
- Generator 실제 토큰 스트리밍 (`pipeline-progress-streaming` 피처에서 처리)
- 답변 복사 버튼 등 추가 UI 기능
