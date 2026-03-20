# 질문/답변 히스토리 탭 — 설계 검증

---

## 검증 요약

| 항목 | 결과 |
|------|------|
| 이전 리뷰 이슈 반영 | **5/5 해결** |
| 컨셉 → 설계 일관성 | **경미한 불일치 1건** |
| 설계 → 개발 프로세스 일관성 | **양호** |
| 완료 조건 충분성 | **양호** |
| 구현 착수 가능 여부 | **즉시 가능** |

---

## 1. 이전 리뷰 이슈 반영 검증

| 이슈 | 내용 | 반영 여부 |
|------|------|-----------|
| H-1 | QuestionLog.created_at 필드 미검증 | ✅ design.md에 "검증 완료. 마이그레이션 불필요." 명시 |
| M-1 | 50건 × answer 전체 payload 크기 미고려 | ✅ design.md 알려진 제한사항에 향후 answer_preview 검토 언급 |
| M-2 | HistoryTab mount 재조회 동작 미명시 | ✅ design.md 알려진 제한사항 + development_process.md Step 6 주석으로 명시 |
| M-3 | 히스토리 API 접근 제어 미명시 | ✅ design.md 알려진 제한사항에 "내부 운영 도구로 인증 없이 허용" 명시 |
| L-1 | timezone 처리 미명시 | ✅ design.md 알려진 제한사항에 UTC 저장 + 브라우저 로컬 timezone 표시 명시 |

---

## 2. 컨셉 → 설계 불일치

### [L] concept.md "답변 요약(첫 100자)" vs design.md 전체 answer 반환

**concept.md**:
> "질문 텍스트, 답변 요약(첫 100자), 질문 시각"

**design.md**: `GET /api/history` 응답에 전체 `answer` 필드 포함.

설계 단계에서 의도적으로 전체 answer를 반환하는 방향으로 변경했으며(알려진 제한사항에 향후 교체 검토 언급), 기술적으로 합리적인 결정이다. 다만 concept.md가 업데이트되지 않아 두 문서 간 불일치가 있다. 구현에는 영향 없다.

---

## 3. 설계 → 개발 프로세스 일관성

### [L] development_process.md `useEffect` 표기 오타

development_process.md Step 5:
```
useEffect([], [])  ← 오타
```

올바른 표기: `useEffect(() => { ... }, [])`. 문서 오류이며 구현에는 영향 없다.

### 설계 ↔ 개발 프로세스 전체 일관성: 양호

Step 1~8의 구현 순서가 설계 아키텍처와 일치한다:
- Step 1: history.py → design.md API 엔드포인트 섹션
- Step 3: api.ts → design.md api.ts 섹션
- Step 4: HistoryItem.tsx → design.md HistoryItem.tsx 섹션
- Step 5: HistoryTab.tsx → design.md HistoryTab.tsx 섹션
- Step 6: page.tsx → design.md page.tsx 섹션

---

## 4. 신규 발견 이슈

### [L] `QuestionLog.sources` 타입 불확실

design.md API 코드:
```python
"sources": log.sources or [],
```

`QuestionLog.sources` 필드가 JSON 컬럼인지 Text 컬럼인지 design.md에 명시되지 않았다. JSON 컬럼이면 `log.sources`가 이미 Python list로 반환되어 `or []`이 적절하다. Text 컬럼이면 `json.loads(log.sources) if log.sources else []`로 처리해야 한다.

ask.py에서 sources를 저장할 때 사용하는 컬럼 타입을 implementation 전 확인 필요.

### [L] `HistoryItem.tsx` - `elapsedSec` 조건 표현 불일치

design.md 코드:
```typescript
{elapsedSec && <span className="ml-2">⏱ {elapsedSec}초</span>}
```

`elapsedSec`이 `0`이면 falsy로 평가되어 표시되지 않는다. 처리 시간이 0ms(매우 빠른 응답)이면 0초가 표시되지 않는다. 대신 `{elapsedSec !== null && ...}` 또는 `{elapsedSec != null && ...}` 패턴이 안전하다.

### [L] `GET /api/history` 응답의 `items` 래퍼 vs 직접 배열

design.md 백엔드 응답:
```python
return {"items": [...]}
```

design.md api.ts:
```typescript
export interface HistoryResponse {
  items: HistoryItem[];
}
```

일관성 있게 구현되어 있다. 다만 향후 페이지네이션 추가 시 `{"items": [...], "total": N, "offset": M}` 확장이 자연스럽다는 점에서 현재 설계는 적절하다.

---

## 5. 완료 조건 충분성 검토

development_process.md 완료 조건:
- [x] `GET /api/history` 응답 정상 (최신순 50건) — 명확
- [x] 히스토리 탭 클릭 시 목록 표시 — 명확
- [x] 항목 클릭 시 답변/출처 확장 — 명확
- [x] 빈 목록 시 안내 메시지 표시 — 명확
- [x] 날짜가 한국어 형식으로 표시 — 명확

**추가 제안**: "sources 컬럼 타입 확인 완료 (`log.sources or []` 정상 동작)" 항목 추가.

---

## 6. 구현 착수 조건

**즉시 착수 가능**: 전제 조건이 모두 충족되어 있다.

- QuestionLog.created_at 필드 검증 완료 ✅
- DB 마이그레이션 불필요 ✅
- `ui-ux-improvements` 완료 후 권장 (page.tsx 탭 구조 공유, 충돌 방지)

**구현 전 확인 사항**: `QuestionLog.sources` 컬럼 타입 (JSON vs Text) 확인 후 역직렬화 처리 결정.
