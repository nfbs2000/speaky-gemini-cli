# 32b장: Core Instrumentation — courseEvidence() helper와 call site

> **이 장의 기준**: 이 장은 core source에 실제로 들어간 Course Evidence
> instrumentation을 다룬다. 원칙은 작게, branch 뒤에, 동작 변경 없이 기록하는
> 것이다.

## 이 장의 질문

OTel에 안 나오는 core 내부 결정을 어떻게 코드 레벨에서 기록했는가?

답은 하나의 helper와 몇 개의 작은 call site다.

```text
packages/core/src/telemetry/courseEvidence.ts
packages/core/src/context/chatCompressionService.ts
packages/core/src/scheduler/policy.ts
packages/core/src/core/geminiChat.ts
```

`packages/core/`는 upstream 소유 영역이다. 그래서 큰 fork를 만들지 않는다.
helper 하나와 실제 runtime decision point 뒤의 작은 `courseEvidence()` 호출만
유지한다.

## helper 구현

helper는 기본적으로 꺼져 있다.

```typescript
export function isCourseEvidenceEnabled(): boolean {
  return parseEnabledFlag(process.env['GEMINI_COURSE_EVIDENCE']);
}

export function courseEvidence(record: CourseEvidenceRecord): void {
  if (!isCourseEvidenceEnabled()) return;
  ...
}
```

켤 때만 JSONL을 쓴다.

```bash
GEMINI_COURSE_EVIDENCE=1 npm run start -- ...
```

출력 위치는 기본적으로 다음이다.

```text
observability/course-evidence/<session-id>.jsonl
```

`GEMINI_COURSE_EVIDENCE_DIR`로 override할 수 있다.

## record shape

```typescript
export interface CourseEvidenceRecord {
  sessionId: string;
  concept: string;
  chapter: string;
  point: string;
  evidenceLevel: CourseEvidenceLevel;
  sourceFile: string;
  sourceFunction: string;
  observation: string;
  projectRoot?: string;
  data?: Record<string, CourseEvidenceScalar>;
}
```

`data`는 scalar만 허용한다. helper는 `undefined`를 버리고, 긴 문자열은 잘라낸다.
이렇게 해서 full payload 저장을 막는다.

## Call Site 1: token budget

위치:

```text
packages/core/src/context/chatCompressionService.ts:195
```

핵심 branch:

```typescript
if (
  functionResponseTokenCounter + tokens >
  COMPRESSION_FUNCTION_RESPONSE_TOKEN_BUDGET
) {
  courseEvidence({
    concept: 'token_budget',
    chapter: '12',
    point: 'truncateHistoryToBudget.function_response_budget',
    evidenceLevel: 'observed',
    data: {
      budgetTokens,
      runningTokensBefore,
      responseTokens,
      toolName,
    },
  });
}
```

이 기록은 "프롬프트에 token budget이 있었다"가 아니다. 실제 function response가
budget을 넘어서 truncation branch를 탔다는 runtime 증거다.

## Call Site 2: auto compaction

위치:

```text
packages/core/src/context/chatCompressionService.ts:297
```

핵심 값:

```typescript
const shouldCompress = originalTokenCount >= thresholdTokens;
courseEvidence({
  concept: 'auto_compaction',
  chapter: '09',
  point: 'chatCompressionService.threshold_check',
  evidenceLevel: 'observed',
  data: {
    force,
    originalTokenCount,
    thresholdRatio: threshold,
    modelTokenLimit,
    thresholdTokens,
    shouldCompress,
  },
});
```

`shouldCompress=false`도 의미가 있다. 실패가 아니라 "이번 run에서는 threshold
아래" 였다는 관측이다.

## Call Site 3: permission branch

위치:

```text
packages/core/src/scheduler/policy.ts:84
```

핵심 값:

```typescript
courseEvidence({
  concept: 'permission_branch',
  chapter: '04',
  point: 'checkPolicy.permission_decision',
  evidenceLevel: 'observed',
  observation: `Policy check selected ${branch}`,
  data: {
    decision,
    effectiveDecision,
    branch,
    approvalMode,
    interactive,
    isClientInitiated,
    hasAdditionalPermissions,
    toolName,
    ruleSource,
  },
});
```

이 기록은 tool name이 아니라 policy engine의 decision과 effective branch를
남긴다. 그래서 "권한 분기가 실제로 있었는가"를 source-level로 확인할 수 있다.

## Call Site 4: runtime retry

위치:

```text
packages/core/src/core/geminiChat.ts:510
packages/core/src/core/geminiChat.ts:807
```

mid-stream retry와 connection retry는 각각 다른 point로 기록된다.

기록 값은 다음처럼 작다.

- `branch`
- `status`
- `attempt`
- `maxAttempts`
- `delayMs`
- `errorType`
- `model`
- `retryable`

여기서도 rate limit은 status를 봐야 한다. `status=allowed`나 `isFailure=false`는
감점/실패 evidence가 아니다.

## Test

`packages/core/src/telemetry/courseEvidence.test.ts`는 두 가지를 검증한다.

- 기본값에서는 아무 파일도 쓰지 않는다.
- `GEMINI_COURSE_EVIDENCE=1`이면 JSONL 한 줄을 쓰고 scalar data만 남긴다.

이 테스트가 중요한 이유는 Course Evidence가 항상 켜진 telemetry가 아니라 proof
run에서만 켜는 계측이라는 계약을 고정하기 때문이다.

## Upstream sync 경계

`packages/core/` 전체를 보호 디렉터리로 만들면 upstream과 충돌한다. 그래서
`.claude/skills/upstream-sync/SKILL.md`는 Course Evidence를 다음처럼 유지하라고
정한다.

```text
packages/core/src/telemetry/courseEvidence.ts helper
작은 courseEvidence() call site
chatCompressionService / scheduler/policy / core/geminiChat 관찰 지점 확인
```

## 요약

- Course Evidence는 core source에 작게 들어간다.
- 실제 branch 뒤에서만 observed로 기록한다.
- helper는 기본 off이고 proof run에서만 켠다.
- 저장 값은 scalar runtime metadata뿐이다.
