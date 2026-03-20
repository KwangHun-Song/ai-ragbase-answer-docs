# UI/UX 개선 — 설계 검증

---

## 검증 요약

| 항목 | 결과 |
|------|------|
| 이전 리뷰 이슈 반영 | **4/4 해결, 1건 부분 반영** |
| 컨셉 → 설계 일관성 | **불일치 1건 (중간)** |
| 설계 → 개발 프로세스 일관성 | **양호** |
| 완료 조건 충분성 | **양호** |
| 구현 착수 가능 여부 | **즉시 가능** |

---

## 1. 이전 리뷰 이슈 반영 검증

| 이슈 | 내용 | 반영 여부 |
|------|------|-----------|
| H-1 | IME 입력 중 Enter 제출 (isComposing 누락) | ✅ development_process.md Step 3 + design.md에 `!e.nativeEvent.isComposing` 반영 |
| M-1 | pipeline-progress-streaming 구현 순서 충돌 위험 | ✅ development_process.md 전제 조건 없음(독립), 참고 섹션에 연계 명시 |
| M-2 | 제출 후 입력창 유지 시 isLoading 중 편집 가능 여부 미명시 | ⚠️ 부분 반영 (아래 상세 참조) |
| L-1 | `_split_into_paragraphs` 선행 공백 처리 동작 | ✅ design.md 코드에 `if p.strip()` 명시, 동작이 코드로 명확함 |
| L-2 | E2E 테스트 IME 시나리오 범위 미명시 | ✅ development_process.md Step 5에 `npx playwright test` 언급, 영문 입력으로 대체 테스트 가능 |

### M-2 부분 반영 상세

design.md 알려진 트레이드오프:
> "Enter 실수 제출: `isLoading` 중에는 무시되므로 중복 전송 없음"

`isLoading` 중 제출이 막히는 것은 명시됐으나, textarea가 `disabled` 처리되는지 여부는 여전히 불명확하다. `disabled` 없이 편집 가능하다면 사용자가 로딩 중 내용을 수정하고 Enter를 눌렀을 때 내용은 바뀌어 있으나 제출은 안 된다는 UX가 발생한다. 설계 의도를 명시할 필요가 있다.

---

## 2. 컨셉 → 설계 불일치

### [M] concept.md 방법 A 토큰 조합 로직 오류

**concept.md 방법 A 설명**:
```typescript
// 변경 후: 단락 구분자 복원하여 이어붙임
onToken: (token) => setAnswer((prev) => prev + (prev ? "\n\n" : "") + token)
```

**design.md 실제 구현**:
```typescript
onToken: (token) => setAnswer((prev) => prev + token)
```

design.md가 올바르다. 단락 구분자(`\n\n`)는 `_split_into_paragraphs` 호출부에서 이미 각 토큰에 복원되어 있으므로(`content = para if i == 0 else "\n\n" + para`), 프론트엔드에서 추가로 `\n\n`을 삽입하면 단락 구분이 중복된다.

concept.md의 방법 A 설명이 설계 확정 전 단계의 내용으로 남아 있어 잘못된 구현을 유발할 수 있다. **구현 전 concept.md 수정 필요**.

---

## 3. 설계 → 개발 프로세스 일관성

### 전체 일관성: 양호

| Step | 설계 문서 참조 | 일치 여부 |
|------|---------------|-----------|
| Step 1: ask.py 단락 분할 | design.md 섹션 1 | ✅ |
| Step 2: page.tsx 토큰 조합 | design.md 섹션 2 | ✅ |
| Step 3: QuestionForm.tsx Enter/IME | design.md 섹션 3 | ✅ `isComposing` 포함 |
| Step 4: QuestionForm.tsx 입력창 유지 | design.md 섹션 4 | ✅ |
| Step 5: E2E 테스트 수정 | design.md E2E 섹션 | ✅ |

---

## 4. 신규 발견 이슈

### [M] isLoading 중 textarea 상태 미명시 (M-2 미완 연장)

design.md와 development_process.md 어디에도 로딩 중 textarea `disabled` 여부가 명시되지 않았다.

현재 `QuestionForm.tsx`가 `isLoading` prop을 받아 제출 버튼을 비활성화하는 것은 자연스러우나, textarea 자체를 `disabled` 처리하지 않으면:
- 사용자가 로딩 중 입력창 내용을 수정 가능
- Enter를 눌러도 제출은 안 됨 (`isLoading` 체크로 막힘)
- 로딩 완료 시 수정된 내용이 남아 있어 사용자가 의도치 않게 변경된 질문을 전송할 수 있음

**수정 방향**: design.md 섹션 4 또는 알려진 트레이드오프에 명시:
> "로딩 중 textarea 상태: `disabled` 처리 없이 편집 가능. 로딩 중 수정된 내용은 다음 제출에 반영됨."

또는 `disabled={isLoading}` 추가를 설계에 포함.

### [L] design.md `handleKeyDown` 타입 불일치

design.md 변경 전 코드:
```typescript
const handleKeyDown = (e: KeyboardEvent<HTMLTextAreaElement>) => {
```

변경 후 코드:
```typescript
const handleKeyDown = (e: React.KeyboardEvent<HTMLTextAreaElement>) => {
```

`e.nativeEvent.isComposing`을 사용하기 위해 `React.KeyboardEvent`로 변경하는 것은 올바르다. `nativeEvent`는 React 이벤트 래퍼의 속성이기 때문. development_process.md Step 3에도 "타입 변경: `KeyboardEvent<HTMLTextAreaElement>` → `React.KeyboardEvent<HTMLTextAreaElement>`"로 명시되어 있다. ✅

### [L] E2E 테스트에서 IME isComposing 검증 방법 미명시

Playwright에서 실제 한국어 IME 조합 시뮬레이션은 어렵다. development_process.md Step 5에 E2E 테스트 수정 항목이 있으나, isComposing 관련 테스트를 어떻게 처리할지(건너뜀/영문 대체/compositionstart 이벤트 모킹) 명시되지 않았다.

**수정 방향**: Step 5에 추가:
> "IME 관련 테스트: Playwright의 한국어 IME 시뮬레이션 미지원으로 인해 영문 입력으로 Enter 제출 테스트만 수행. isComposing 동작은 브라우저 수동 검증 항목으로 완료 조건에 포함."

---

## 5. 완료 조건 충분성 검토

development_process.md 완료 조건:
- [x] 마크다운 응답이 제목/수평선/볼드 등 정상 렌더링 — 명확
- [x] Enter로 제출 동작 — 명확
- [x] Shift+Enter로 줄바꿈 동작 — 명확
- [x] 한국어 입력 중 받침 확정 Enter 시 제출 안 됨 — **브라우저 수동 검증 필요 (Playwright 미지원)**
- [x] 제출 후 입력창에 이전 질문이 남아 있음 — 명확
- [x] E2E 테스트 통과 — 명확

전체적으로 충분하다. 다만 "한국어 IME" 항목은 자동 테스트가 불가하므로 수동 검증 방법을 팀 내에서 합의 필요.

---

## 6. 구현 착수 조건

**즉시 착수 가능**: 다른 피처 의존성 없이 독립 구현 가능.

**구현 전 확인 사항**:
1. **concept.md 방법 A 토큰 조합 코드 수정** — `"\n\n"` 중복 삽입 오류 수정 필요 (잘못된 구현 방지)
2. **isLoading 중 textarea 편집 가능 여부 결정** — `disabled` 처리 여부를 팀 내 합의 후 설계에 반영

**구현 후 필수 확인**:
- 한국어 IME 입력 중 Enter 시 제출이 발생하지 않는지 브라우저 수동 검증
- 마크다운 응답 렌더링 변경 전후 비교 확인
