# Markdown Rendering — 리뷰

**리뷰 일자**: 2026-03-09
**리뷰어**: Claude (claude-sonnet-4-6)
**대상 문서**: concept.md, design.md
**구현 상태**: ⚠️ 일부만 (react-markdown 설치됨, remark-gfm·typography 미설치)

---

## 현재 코드 상태

| 항목 | 상태 |
|------|------|
| `react-markdown ^10.1.0` | ✅ 설치됨 |
| `remark-gfm` | ❌ 미설치 |
| `@tailwindcss/typography` | ❌ 미설치 |
| `HistoryItem.tsx` | `prose prose-sm prose-gray` 클래스 사용 중이나 typography 플러그인 없어 무효 |
| `page.tsx` 답변 렌더링 | ReactMarkdown 사용 여부 및 방식 확인 필요 |
| `generator.py _SYSTEM_PROMPT_STREAM` | 기본 "Format your answer in markdown" 지시만 있음 — 구조화 지시 미흡 |

---

## 설계 품질 평가

**세 피처 중 가장 명확하고 즉시 실행 가능한 설계**. 현재 코드 상태 진단이 정확하며 변경 범위가 좁고 위험도가 낮음.

### 잘 된 점

- 현재 코드의 문제점(`remark-gfm` 미설치, `prose` 클래스 무효)을 설계 문서 자체에서 정확히 진단
- Tailwind v4의 CSS 기반 플러그인 등록(`@plugin`)을 올바르게 파악
- QA 히스토리 탭(`HistoryItem.tsx`)도 범위에 포함 — 렌더링 불일치 방지
- XSS 방지 언급 — `dangerouslySetInnerHTML` 미사용 원칙 명시

---

## 검토 의견

### [H-1] `AnswerDisplay.tsx` 컴포넌트 존재 여부 불일치

**문제**: 설계 문서는 `AnswerDisplay.tsx`를 수정 대상으로 명시하지만, 현재 코드에는 해당 컴포넌트가 없음. 답변 렌더링은 `page.tsx` 내부에서 인라인으로 처리됨.

**권장**: 구현 전 `page.tsx`의 답변 렌더링 위치를 확인하여 설계 문서의 `AnswerDisplay.tsx` 코드 예시를 `page.tsx` 수정으로 대응할지, 신규 컴포넌트를 추출할지 결정 필요. 신규 컴포넌트 추출이 재사용성 측면에서 더 좋으나 파일 수가 늘어남.

---

### [M-1] generator.py 프롬프트가 Adaptive RAG와 충돌 가능

**문제**: `generator.py`의 `_SYSTEM_PROMPT_STREAM`을 이 피처와 Adaptive RAG가 각각 수정함.

```
Markdown Rendering: 마크다운 구조화 지시 강화
Adaptive RAG:       자기 질문 추론 지시 추가
```

두 피처를 순서 없이 병렬 구현하면 프롬프트가 충돌하거나 어느 한쪽 변경이 덮어씌워질 수 있음.

**권장**: **Markdown Rendering을 먼저 구현하여 generator 프롬프트를 확정**한 뒤 Adaptive RAG가 자기 질문 지시를 추가하는 방식으로 순서 명확화.

---

### [L-1] prose 클래스의 Tailwind v4 동작 재확인 필요

설계 문서도 알려진 제한사항으로 언급했으나, Tailwind v4 + `@tailwindcss/typography` 조합에서 `prose-gray`, `prose-sm` 등 modifier 클래스가 예상대로 작동하는지 로컬 빌드 후 확인 필요. v4에서는 일부 prose 색상 modifier 동작이 변경됨.

---

### [L-2] 스트리밍 중 불완전 마크다운 시각적 깜빡임

설계 문서에서 인지하고 있는 제한사항. `react-markdown`이 gracefully 처리하나, 특히 표(`|`)는 줄이 완성되기 전까지 파이프 문자가 그대로 노출됨. 현재 단계에서는 허용 가능하며 추후 개선 사항으로 남겨두는 것이 적절.

---

## 구현 시 체크리스트

- [ ] `npm install remark-gfm @tailwindcss/typography`
- [ ] `globals.css`에 `@plugin "@tailwindcss/typography"` 추가
- [ ] `page.tsx` 답변 렌더링 위치 확인 → `remarkPlugins={[remarkGfm]}` 추가
- [ ] `HistoryItem.tsx` 동일하게 `remarkGfm` 적용
- [ ] `generator.py _SYSTEM_PROMPT_STREAM` 구조화 마크다운 지시 강화 (##, **bold**, 표 등)
- [ ] 로컬 빌드 후 prose 스타일 적용 확인
- [ ] 스트리밍 중 표 렌더링 동작 시각 확인
