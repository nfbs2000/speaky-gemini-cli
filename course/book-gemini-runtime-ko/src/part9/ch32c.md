# 32c장: Projection Pipeline — JSONL에서 OTel과 Trajectory까지

> **이 장의 기준**: 이 장은 core가 남긴
> `observability/course-evidence/*.jsonl`이 어떻게 Desktop Runtime Evidence
> pipeline 안으로 들어와 normalized event, OTel attribute, trajectory summary가
> 되는지 설명한다.

## 이 장의 질문

core helper가 JSONL을 남긴 뒤, 그 파일은 어떻게 화면과 OTel/trajectory에서 읽을
수 있는 증거가 되는가?

파이프라인은 다음과 같다.

```text
course evidence JSONL
  -> runtime session resolver
  -> runtime export
  -> normalizedEventsFromCourseEvidence()
  -> raw archive row + normalized event
  -> buildOtelTrace()
  -> buildCourseEvidenceSummary()
```

## 코드 앵커

| 앵커               | 위치                                                                      | 읽을 포인트                                                |
| ------------------ | ------------------------------------------------------------------------- | ---------------------------------------------------------- |
| File path          | `desktop/electron/handlers/book-visualization-runtime-session.ts:52`      | session id로 JSONL path를 만든다.                          |
| Stats lookup       | `desktop/electron/handlers/book-visualization-runtime-session.ts:103`     | 후보 session의 event count를 읽는다.                       |
| Type               | `desktop/electron/handlers/book-visualization-types.ts:98`                | `CourseEvidenceRecord` shape다.                            |
| Read JSONL         | `desktop/electron/handlers/book-visualization-runtime-export.ts:93`       | JSONL 최근 라인을 읽는다.                                  |
| Normalize          | `desktop/electron/handlers/book-visualization-event-normalization.ts:560` | `course.evidence` event로 바꾼다.                          |
| Merge export       | `desktop/electron/handlers/book-visualization-runtime-export.ts:332`      | runtime events와 course events를 합친다.                   |
| OTel attrs         | `desktop/electron/handlers/book-visualization-otel.ts:244`                | `llm.course.*` attribute를 만든다.                         |
| Concept summary    | `desktop/electron/handlers/book-visualization-otel.ts:744`                | configured/observed/not_observed concept summary를 만든다. |
| Trajectory summary | `desktop/electron/handlers/book-visualization-trajectory.ts:108`          | trajectory artifact에 course evidence summary를 넣는다.    |

## 1. session resolver가 JSONL 파일을 찾는다

Course Evidence 파일 위치는 session id에서 결정된다.

```typescript
export function courseEvidenceFilePath(projectPath: string, sessionId: string) {
  const safe = sessionId.replace(/[^a-zA-Z0-9_-]/g, '_');
  return path.join(
    projectPath,
    'observability',
    'course-evidence',
    `${safe}.jsonl`,
  );
}
```

Runtime Evidence session context는 후보 session id들을 만들고, 그중 JSONL이
있는지 확인한다. 있으면 다음 availability를 붙인다.

- `courseEvidenceEventCount`
- `courseEvidenceFilePath`
- `courseEvidenceFileSize`
- `courseEvidenceUpdatedAt`
- `courseEvidenceSessionId`

이 정보 덕분에 UI는 export 전에도 "현재 세션에 강좌 증거가 몇 개 있는가"를
표시할 수 있다.

## 2. Runtime export가 기존 event에 합친다

export 단계는 기존 runtime event와 Course Evidence event를 합친다.

```typescript
const courseEvidenceEvents = selected.courseEvidenceFilePath
  ? readCourseEvidenceEvents(selected.courseEvidenceFilePath)
  : [];

const events = [
  ...runtimeEvents,
  ...normalizedEventsFromCourseEvidence(courseEvidenceEvents, runId),
];
```

그리고 raw archive row에도 추가한다.

```typescript
rawArchiveRows.push(
  ...rawArchiveRowsFromCourseEvidence(courseEvidenceEvents, runId),
);
```

따라서 Course Evidence는 별도 dashboard가 아니라 같은 `normalized-events.json`,
`otel-trace.json`, `trajectory-evaluation.json`으로 들어간다.

## 3. JSONL은 `course.evidence` normalized event가 된다

`normalizedEventsFromCourseEvidence()`는 JSONL record를 다음 구조로 만든다.

```text
eventType: course.evidence
actor: runtime
level: event.evidenceLevel
keyword: concept
claimId: point
claim: observation
resultPreview: observation
rawType: course_evidence
metadata:
  concept
  chapter
  point
  evidenceLevel
  sourceFile
  sourceFunction
  data
```

field mapping은 다음과 같다.

| JSONL field      | normalized field                    | 의미                                    |
| ---------------- | ----------------------------------- | --------------------------------------- |
| `concept`        | `keyword`, `metadata.concept`       | 강좌 개념 id                            |
| `chapter`        | `documentTitle`, `metadata.chapter` | 책 장 번호                              |
| `point`          | `claimId`, `metadata.point`         | source 안의 관찰 지점                   |
| `evidenceLevel`  | `level`, `metadata.evidenceLevel`   | configured/observed/inferred/not_proven |
| `sourceFile`     | `metadata.sourceFile`               | core source 파일                        |
| `sourceFunction` | `metadata.sourceFunction`           | core 함수                               |
| `observation`    | `claim`, `resultPreview`            | 사람이 읽을 관찰 문장                   |
| `data`           | `metadata.data`                     | scalar runtime 값                       |

이제 Course Evidence는 다른 normalized event와 같은 contract를 가진다.

## 4. OTel attribute로 투영한다

`courseEvidenceAttributes()`는 `course.evidence` event를 `llm.course.*`로
만든다.

대표 attribute:

- `llm.course.concept`
- `llm.course.chapter`
- `llm.course.point`
- `llm.course.evidence_level`
- `llm.course.source_file`
- `llm.course.source_function`
- `llm.course.observation`
- `llm.course.data.decision`
- `llm.course.data.branch`
- `llm.course.data.status`
- `llm.course.data.attempt`
- `llm.course.data.retryable`
- `llm.course.data.shouldCompress`

전체 trace에는 concept summary도 들어간다.

- `llm.course.concepts.configured`
- `llm.course.concepts.observed`
- `llm.course.concepts.not_observed`
- `llm.course.concept.count.configured`
- `llm.course.concept.count.observed`
- `llm.course.concept.observed_counts_json`
- `llm.course.observation_rule`

이 구조 때문에 OTel에 원래 없던 core branch가 OTel에서 검색 가능한 attribute가
된다. 단, 원천은 OTel collector가 아니라 core instrumentation이다.

## 5. Trajectory summary로 들어간다

trajectory builder는 `course.evidence`를 따로 모아 summary를 만든다.

```text
eventCount
byConcept
byEvidenceLevel
concepts
operationalSignals
failureEvidence
```

또 각 course evidence event를 trajectory step으로도 넣는다.

```text
thought: Observed course concept evidence: <concept>.
action: course.evidence <concept>/<point>
observation:
  <observation>
  evidenceLevel=<level>
  source=<sourceFile>#<sourceFunction>
```

여기서 `thought`는 hidden chain-of-thought가 아니다. visible event metadata에서
만든 관찰 라벨이다.

## 요약

- JSONL은 session resolver가 찾는다.
- runtime export가 기존 runtime events에 `course.evidence`를 합친다.
- OTel에는 `llm.course.*` attribute로 들어간다.
- trajectory에는 concept count, evidence level, sourceEventIds가 보존된다.
