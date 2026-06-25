# 31b장: SDK/Core 조립 — Config, Scheduler, LegacyAgentSession

> **이 장의 기준**: 이 장은 Electron main process가 Gemini CLI core를 어떻게
> SDK처럼 임베드하는지 설명한다. 핵심은 `@google/gemini-cli-sdk`를 직접
> 호출했는지 여부가 아니라, Desktop이 어떤 core public surface를 runtime으로
> 삼았는지다.

## 이 장의 질문

`GeminiProcess`는 Gemini를 child process로 실행하는가, 아니면 core runtime을
직접 조립하는가?

현재 Desktop Chat의 실제 실행 경로는 `@google/gemini-cli-core`를 직접 조립한다.
`desktop/package.json`에는 `@google/gemini-cli-core`와
`@google/gemini-cli-sdk`가 둘 다 들어 있지만, Electron Chat runtime은
`GeminiCliAgent.session().sendStream()`을 직접 import하지 않는다. 대신 `Config`,
`Scheduler`, `LegacyAgentSession`을 main process에서 만든다.

## 코드 앵커

| 앵커               | 위치                                          | 읽을 포인트                                                  |
| ------------------ | --------------------------------------------- | ------------------------------------------------------------ |
| Core imports       | `desktop/electron/core/gemini-process.ts:11`  | `@google/gemini-cli-core`에서 runtime 타입을 가져온다.       |
| Start session      | `desktop/electron/core/gemini-process.ts:359` | env, provider, model, cwd, approval mode를 정한다.           |
| Core config        | `desktop/electron/core/gemini-process.ts:604` | `new Config(...)`가 Desktop runtime의 조립 루트다.           |
| Auth/init          | `desktop/electron/core/gemini-process.ts:638` | auth refresh와 core initialize를 수행한다.                   |
| Scheduler          | `desktop/electron/core/gemini-process.ts:644` | event-driven scheduler를 붙인다.                             |
| LegacyAgentSession | `desktop/electron/core/gemini-process.ts:651` | core Gemini client와 scheduler를 runtime session으로 묶는다. |
| Runtime send       | `desktop/electron/core/gemini-process.ts:679` | 실제 prompt parts를 runtime에 넣는다.                        |
| SDK comparison     | `packages/sdk/src/session.ts:47`              | 공식 SDK도 core `Config` 위에서 동작한다.                    |

## 1. Desktop Chat의 핵심 import

`GeminiProcess`는 다음 core 타입을 직접 import한다.

```typescript
import {
  ApprovalMode,
  AuthType,
  Config,
  getAuthTypeFromEnv,
  LegacyAgentSession,
  MessageBusType,
  ROOT_SCHEDULER_ID,
  Scheduler,
  ToolConfirmationOutcome,
} from '@google/gemini-cli-core';
```

이 구조는 "CLI binary를 spawn한다"와 다르다. Electron main process 안에 core
runtime을 조립하고, 그 runtime의 event를 받아 Desktop UI로 다시 흘린다.

## 2. startSession은 runtime 조건을 확정한다

`GeminiProcess.startSession()`은 실행 전에 다음 조건을 정한다.

- repo env와 provider env를 로드한다.
- provider별 model 이름을 정규화한다.
- `workingDirectory`를 `cwd`로 고정한다.
- `permissionMode`를 `ApprovalMode`로 변환한다.
- app session id와 별개로 CLI session id를 만든다.
- 기존 conversation state가 있으면 history를 이어 붙일 준비를 한다.
- `session:started`, `system/init`, `prompt_submitted` 같은 시작 이벤트를
  emit한다.

이 단계에서 model/cwd/session id가 확정된다. 그래서 이후 화면의 세션 strip,
history row, artifact path가 같은 session id를 기준으로 묶일 수 있다.

## 3. runSessionTurn이 core runtime을 만든다

실제 조립은 `runSessionTurn()`에서 일어난다.

```typescript
const config = new Config({
  sessionId: state.cliSessionId,
  targetDir: state.cwd,
  cwd: state.cwd,
  debugMode: false,
  model: state.model,
  approvalMode: state.approvalMode,
  userMemory: state.instructions,
  interactive: false,
  enableHooks: false,
  extensionsEnabled: false,
  mcpEnabled: !!params.mcpServers,
  enableAgents: true,
  enableEventDrivenScheduler: true,
  skillsSupport: true,
  adminSkillsEnabled: true,
  continueOnFailedApiCall: true,
  retryFetchErrors: true,
});
```

여기서 Desktop 실행의 성격이 결정된다.

- `interactive: false`: 터미널 UI가 아닌 Electron event runtime이다.
- `enableEventDrivenScheduler: true`: tool execution을 message bus로 관측한다.
- `skillsSupport: true`: skill activation surface를 켠다.
- `approvalMode`: UI 권한 모드가 core policy로 들어간다.
- `retryFetchErrors`: fetch retry를 runtime policy로 다룬다.

그 다음 auth와 초기화를 수행한다.

```typescript
const authType = getAuthTypeFromEnv() || AuthType.LOGIN_WITH_GOOGLE;
await config.refreshAuth(authType);
await config.initialize();
```

history가 있으면 `config.getGeminiClient().resumeChat(...)`으로 이어 붙인다.

## 4. Scheduler와 LegacyAgentSession

Desktop은 scheduler를 따로 만든다.

```typescript
const scheduler = new Scheduler({
  context: config,
  messageBus: config.getMessageBus(),
  schedulerId: ROOT_SCHEDULER_ID,
});
```

그리고 `LegacyAgentSession`을 만든다.

```typescript
const runtime = new LegacyAgentSession({
  client: config.getGeminiClient(),
  scheduler,
  config,
  promptId: `${state.cliSessionId}-${Date.now()}`,
});
```

마지막 실행 시작점은 이것이다.

```typescript
await runtime.send({ message: promptParts as never });
```

이 한 줄 뒤부터 모델 호출, tool request, tool response, permission request,
final result가 core event로 나온다.

## 5. 공식 SDK와의 차이

`packages/sdk/src/session.ts`의 `GeminiCliSession`도 core `Config`를 만들고,
`client.sendMessageStream()`을 돌린 뒤 tool call이 있으면
`scheduleAgentTools()`를 호출한다.

좁은 의미의 SDK loop는 다음 구조다.

```typescript
const stream = client.sendMessageStream(request, abortSignal, sessionId);

for await (const event of stream) {
  yield event;
  if (event.type === GeminiEventType.ToolCallRequest) {
    toolCallsToSchedule.push(...);
  }
}

const completedCalls = await scheduleAgentTools(...);
request = functionResponses;
```

Desktop은 이 SDK class를 직접 쓰지 않고 `LegacyAgentSession`을 쓴다. 하지만 같은
core runtime 위에서 동작한다.

정확한 표현은 이것이다.

```text
Desktop Chat은 Gemini CLI core를 SDK처럼 임베드한다.
하지만 현재 Chat path가 @google/gemini-cli-sdk의 GeminiCliSession을 직접 호출한다고
말하면 과장이다.
```

## 요약

- Desktop Chat은 core runtime을 main process에서 직접 조립한다.
- 조립 루트는 `Config`, 실행 상태 기계는 `Scheduler`, 실행 session은
  `LegacyAgentSession`이다.
- 실제 시작점은 `runtime.send({ message })`다.
- 공식 SDK는 비교 대상이며, 현재 Desktop Chat의 직접 호출 경로는 core
  embedding이다.
