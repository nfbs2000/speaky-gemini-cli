# 31c장: Runtime Event 시각화 — stream, archive, history

> **이 장의 기준**: 이 장은 Gemini 실행 결과가 Electron 화면에서 어떻게 보이는지
> 다룬다. 핵심은 event를 한 번 받고 끝내는 것이 아니라, 같은 runtime event를
> streaming UI, archive, normalized history, artifact panel에 동시에 연결하는
> 구조다.

## 이 장의 질문

`runtime.send()` 이후 core에서 나온 사건은 어떻게 Electron 화면의 streaming
text, tool activity, permission UI, history card가 되는가?

실행 후 경로는 다음과 같다.

```text
LegacyAgentSession runtime events
  -> attachRuntimeHandlers()
  -> GeminiProcess.emit()
  -> renderer gemini:event
  -> persistence / raw archive
  -> normalized-events.json
  -> History / Observation / artifact panels
```

## 코드 앵커

| 앵커               | 위치                                                  | 읽을 포인트                                         |
| ------------------ | ----------------------------------------------------- | --------------------------------------------------- |
| Runtime handler    | `desktop/electron/core/gemini-process.ts:682`         | core event를 Desktop event로 바꾼다.                |
| Message event      | `desktop/electron/core/gemini-process.ts:690`         | agent text/thought를 assistant stream으로 누적한다. |
| Tool request       | `desktop/electron/core/gemini-process.ts:726`         | tool request를 content block event로 보낸다.        |
| Tool response      | `desktop/electron/core/gemini-process.ts:773`         | tool result를 user tool_result message로 보낸다.    |
| Permission request | `desktop/electron/core/gemini-process.ts:865`         | policy confirmation을 UI 요청으로 바꾼다.           |
| Turn finish        | `desktop/electron/core/gemini-process.ts:953`         | result/session ended를 emit한다.                    |
| Event emit         | `desktop/electron/core/gemini-process.ts:1023`        | UI 전송, archive, persistence를 같이 수행한다.      |
| Archive            | `desktop/electron/core/gemini-evidence-archive.ts:34` | raw JSONL과 normalized JSON을 저장한다.             |
| Normalizer         | `desktop/electron/core/llm-event-normalizer.ts:272`   | raw event를 monitoring event로 바꾼다.              |
| Renderer handling  | `desktop/src/store/useConversationStore.ts:1095`      | SDK style event wrapper를 풀고 store에 반영한다.    |

## 1. attachRuntimeHandlers가 event adapter다

`attachRuntimeHandlers()`는 core runtime에서 나온 event를 Desktop event
language로 바꾼다.

| core/runtime event          | Desktop emit                                 | 화면 의미                         |
| --------------------------- | -------------------------------------------- | --------------------------------- |
| `message`                   | `assistant`                                  | assistant text/thinking streaming |
| `tool_request`              | `content_block_start` / `content_block_stop` | tool use 시작                     |
| `tool_response`             | `user` with `tool_result`                    | tool result 도착                  |
| `usage`                     | active usage update                          | token usage 갱신                  |
| `error`                     | latest error state                           | 실패 상태 저장                    |
| `agent_end`                 | `result` 또는 `session:error`                | 턴 종료                           |
| `TOOL_CONFIRMATION_REQUEST` | `permission_request`                         | 권한 승인 UI 필요                 |
| `ASK_USER_REQUEST`          | `ask_user_question`                          | 사용자 답변 UI 필요               |

이 표가 Electron 시각화의 기본 단위다. 화면은 모델 텍스트만 보여 주지 않는다.
도구 요청, 도구 결과, 권한 분기, 질문, 종료 상태까지 같은 session stream에서
받는다.

## 2. assistant stream

`message` event가 오면 `role === 'agent'`인 content를 읽고 `active.turnText`와
`active.turnThinking`에 누적한다. 누적된 결과는 `assistant` event로 renderer에
보낸다.

이 구조 때문에 화면은 final result만 기다리지 않고 streaming text를 계속 갱신할
수 있다.

## 3. tool request와 tool result

`tool_request`는 `content_block_start`로 바뀐다.

```text
content_block.type = tool_use
content_block.id = requestId
content_block.name = tool name
content_block.input = parsed args
```

`tool_response`는 `user` message 안의 `tool_result`로 바뀐다.

```text
message.role = user
content[0].type = tool_result
content[0].tool_use_id = requestId
content[0].is_error = Boolean(isError)
content[0].content = display text
```

이 둘이 같은 `requestId/tool_use_id`를 공유해야 나중에 History와 artifact
review가 "tool use와 tool result가 맞물렸는가"를 판단할 수 있다.

## 4. permission과 question도 runtime event다

permission request는 모델 텍스트가 아니라 message bus에서 온다.

`MessageBusType.TOOL_CONFIRMATION_REQUEST`가 오면 Desktop은 pending permission을
저장하고 `permission_request` event를 emit한다. Plan exit이면 `exit_plan_mode`로
따로 emit한다.

`MessageBusType.ASK_USER_REQUEST`는 `ask_user_question` event가 된다.

이 설계는 권한/질문 UI가 prompt hack으로 처리되지 않게 만든다. core runtime의
실제 message bus 사건이 Electron UI로 올라온다.

## 5. emit은 화면과 archive를 동시에 갱신한다

`GeminiProcess.emit()`은 한 사건을 여러 경로로 보낸다.

```typescript
const event = { ...data, sessionId };
this.archiveEvidenceEvent(sessionId, event);
this.mainWindow.webContents.send('gemini:event', event);
this.eventCallback?.(event);
this.persistEvent(sessionId, data);
```

이것이 시각화의 핵심이다.

- `gemini:event`: 현재 화면의 streaming state를 갱신한다.
- `archiveEvidenceEvent`: raw JSONL과 normalized JSON을 남긴다.
- `eventCallback`: relay/mobile/상위 listener가 받을 수 있다.
- `persistEvent`: DB/session history projection을 갱신한다.

같은 event가 live 화면과 저장된 history를 동시에 만든다.

## 6. archive와 normalized monitoring event

`GeminiEvidenceArchive`는 session별 queue를 두고 다음 파일을 만든다.

```text
observability/data/desktop-runs/<app-session-id>/
  raw-gemini-events.jsonl
  normalized-events.json
```

`normalizeGeminiRuntimeEvent()`는 raw Desktop event를 다음 공용 event로 바꾼다.

| raw event                 | normalized event   | 의미                         |
| ------------------------- | ------------------ | ---------------------------- |
| `system/init`             | `sdk.init`         | model/cwd/session configured |
| `prompt_submitted`        | `prompt.submitted` | user prompt entered runtime  |
| `content_block_start`     | `tool.use`         | tool request observed        |
| `user` with `tool_result` | `tool.result`      | tool response observed       |
| `assistant`               | `assistant.text`   | assistant output observed    |
| `result`                  | `result.completed` | turn completed               |

이 normalized event가 History, Observation, artifact review, OTel projection의
공통 언어가 된다.

## 7. 시각화의 핵심은 하나의 사건 언어다

Electron 화면이 안정적으로 보이는 이유는 각 화면이 provider raw payload를 제각각
해석하지 않기 때문이다.

```text
runtime event
  -> Desktop event
  -> normalized event
  -> UI projection
```

이 구조를 지키면 Chat, History, Observation, OTel export가 같은 session/run을
다르게 해석하지 않는다.

## 요약

- `attachRuntimeHandlers()`는 core event를 Electron UI event로 바꾼다.
- `emit()`은 화면 전송, archive, persistence를 한 번에 수행한다.
- `normalized-events.json`은 Electron monitoring의 공통 언어다.
- part8의 중심은 OTel 자체가 아니라 Electron runtime event 시각화 구조다.
