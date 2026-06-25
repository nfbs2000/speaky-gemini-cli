# 32d장: Course Evidence 시각화와 운영 기준

> **이 장의 기준**: 이 장은 Course Evidence가 화면에서 어떻게 보이는지와 운영할
> 때 어떤 주장을 허용하지 말아야 하는지 정리한다. Course Evidence는 책 검증
> 시스템이 아니라, 책 개념을 실제 runtime branch에서 학습하도록 돕는 시각화
> 표면이다.

## 이 장의 질문

`courseEvidence()` JSONL이 만들어진 뒤 사용자는 화면에서 무엇을 보게 되는가?

현재 UI는 세 곳에서 Course Evidence를 보여 준다.

```text
Runtime Evidence header
Projection History card
Trajectory Artifact Review
```

## 코드 앵커

| 앵커          | 위치                                                                                     | 읽을 포인트                                             |
| ------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| Header wiring | `desktop/src/components/v2/pages/book-visualization/RuntimeEvidenceHeader.tsx:105`       | availability를 spotlight에 넘긴다.                      |
| Spotlight     | `desktop/src/components/v2/pages/book-visualization/CourseEvidenceSpotlight.tsx:8`       | event count, JSONL path, concept groups를 보여 준다.    |
| History card  | `desktop/src/components/v2/pages/book-visualization/ProjectionHistoryRunCard.tsx:41`     | run card에 강좌 증거 event 수를 표시한다.               |
| Status stack  | `desktop/src/components/v2/pages/book-visualization/ProjectionHistoryStatusStack.tsx:84` | 현재 source availability에 course count를 표시한다.     |
| Review reader | `desktop/src/components/v2/pages/book-visualization/TrajectoryArtifactReview.tsx:478`    | artifact 안의 courseEvidence를 읽는다.                  |
| Review UI     | `desktop/src/components/v2/pages/book-visualization/TrajectoryArtifactReview.tsx:121`    | concept count, operational/failure signals를 보여 준다. |

## 1. Runtime Evidence header의 Course Evidence Spotlight

`RuntimeEvidenceHeader`는 session context의 `sourceAvailability`에서 다음 값을
읽는다.

- `courseEvidenceEventCount`
- `courseEvidenceFilePath`
- `courseEvidenceSessionId`

그리고 `CourseEvidenceSpotlight`에 넘긴다.

spotlight는 active 상태에서 다음을 보여 준다.

- observed events 수
- runtime session id
- JSONL path
- 강좌 핵심 개념: Token budget, Auto compaction, Permission branch, Retry /
  rate-limit
- artifact 연결: JSONL, Normalized, OTel attrs, Trajectory input

이 카드는 "프롬프트에 키워드가 있었다"가 아니라 "현재 세션에 core가 남긴
`courseEvidence()` JSONL이 있다"를 보여 준다.

## 2. Projection History card

`ProjectionHistoryRunCard`는 run의
`sourceAvailability.courseEvidenceEventCount`가 0보다 크면
`강좌 증거 n events`를 표시한다.

이 UI는 두 가지를 빠르게 알려 준다.

1. 이 run은 일반 runtime events뿐 아니라 Course Evidence JSONL도 포함했다.
2. run을 열면 trajectory review에서 concept별 summary를 볼 수 있다.

## 3. Trajectory Artifact Review

`TrajectoryArtifactReview`는 artifact의 top-level `courseEvidence` 또는
`deterministicPrecheck.courseEvidence`를 읽는다.

화면에는 다음이 나온다.

- total course evidence event count
- concept count bar
- concept별 help text
- operational signals
- failure evidence
- 개별 evidence item
- source event ids

이 장면이 중요한 이유는 raw JSON만 던지지 않는다는 점이다. 사용자는
`token_budget 3`, `permission_branch 1`, `runtime_retry 2` 같은 concept count를
보고, 필요하면 sourceEventIds와 sourceFile/sourceFunction으로 내려갈 수 있다.

## 4. 운영 기준

Course Evidence는 강좌 flow를 깨지 않아야 한다.

올바른 flow:

```text
book/course prompt
  -> runtime execution
  -> raw
  -> normalized
  -> OTel
  -> trajectory
  -> score/evaluation
  -> coach
  -> report
```

Course Evidence는 이 사이에 들어가되 별도 세계를 만들지 않는다. core가 남긴
JSONL이 normalized event로 흡수되고, 기존 OTel/trajectory/evaluation
pipeline에서 소비된다.

## 5. 허용되는 주장과 아닌 주장

| 주장                                              | 허용 여부 | 이유                                                                    |
| ------------------------------------------------- | --------- | ----------------------------------------------------------------------- |
| `token_budget` branch가 observed다.               | 가능      | core call site가 branch 뒤에서 JSONL을 남겼을 때                        |
| `auto_compaction` threshold가 checked다.          | 가능      | `originalTokenCount`, `thresholdTokens`, `shouldCompress`가 기록됐을 때 |
| permission branch가 observed다.                   | 가능      | policy decision/effectiveDecision/branch가 기록됐을 때                  |
| retry가 있었다.                                   | 가능      | retry branch/status/attempt가 기록됐을 때                               |
| 프롬프트에 `retry`라고 썼으니 retry가 observed다. | 불가      | prompt keyword는 runtime branch가 아니다.                               |
| tool name이 보이니 권한 처리가 됐다.              | 불가      | tool name은 policy branch evidence가 아니다.                            |
| OTel이 core source 조건문을 자동으로 알아냈다.    | 불가      | core instrumentation이 먼저 JSONL을 남겼다.                             |
| `rate_limit status=allowed`는 실패다.             | 불가      | allowed는 정상 운영 상태 신호다.                                        |

## 6. Try 프롬프트

```text
Use part9 as a Course Evidence visualization exercise.

Read:
- courseware/books/gemini-runtime-ko/src/part9/ch32.md
- courseware/books/gemini-runtime-ko/src/part9/ch32b.md
- courseware/books/gemini-runtime-ko/src/part9/ch32c.md
- courseware/books/gemini-runtime-ko/src/part9/ch32d.md
- desktop/src/components/v2/pages/book-visualization/CourseEvidenceSpotlight.tsx
- desktop/src/components/v2/pages/book-visualization/TrajectoryArtifactReview.tsx

Task:
Explain how Course Evidence appears in the UI after core runtime branch
instrumentation has produced JSONL.

Return:
[ui_surfaces]
[course_concept_counts]
[source_event_ids]
[allowed_claims]
[not_supported_claims]
[claim_evidence] as Claim | Evidence | Level | Source
```

## 7. Proof run checklist

실제 run에서는 다음 파일을 확인한다.

```text
observability/course-evidence/<session-id>.jsonl
observability/data/<session-id>/normalized-events.json
observability/data/<session-id>/otel-trace.json
observability/data/<session-id>/projection/trajectory-evaluation.json
```

최소 검증:

```bash
npm run test --workspace @google/gemini-cli-core -- courseEvidence
npm run build --workspace @google/gemini-cli-core
mdbook build courseware/books/gemini-runtime-ko
mdbook test courseware/books/gemini-runtime-ko
```

## 요약

- UI는 Course Evidence를 header, history card, trajectory review에서 보여 준다.
- 화면은 JSONL event count와 concept count를 먼저 보여 주고, sourceEventIds로
  내려갈 수 있게 한다.
- Course Evidence는 책을 검증하는 장치가 아니라 runtime branch를 통해 책 개념을
  학습하게 하는 증거 표면이다.
- OTel 밖의 source-level branch는 core instrumentation 없이는 observed라고 말할
  수 없다.
