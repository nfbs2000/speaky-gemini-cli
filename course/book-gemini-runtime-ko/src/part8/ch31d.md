# 31d장: Desktop Monitoring Try — 실행 경로를 직접 추적하기

> **이 장의 기준**: 이 장은 part8의 실습 장이다. 목표는 프롬프트로 "SDK를
> 설명하게" 하는 것이 아니라, Desktop 앱의 실제 실행 경로와 화면 모니터링 경로를
> source와 artifact로 추적하는 것이다.

## Try 목표

다음 질문에 답할 수 있어야 한다.

1. Renderer는 어떤 API로 Gemini 실행을 요청하는가?
2. Electron main process는 어떤 class가 runtime owner인가?
3. core runtime은 어떤 객체들로 조립되는가?
4. runtime event는 어떤 Desktop event로 바뀌는가?
5. 그 event는 화면과 archive에 어떻게 동시에 남는가?

## 읽을 파일

```text
desktop/src/store/useConversationStore.ts
desktop/electron/preload.ts
desktop/electron/handlers/gemini.ts
desktop/electron/services/relay-client.ts
desktop/electron/core/gemini-process.ts
desktop/electron/core/gemini-evidence-archive.ts
desktop/electron/core/llm-event-normalizer.ts
packages/sdk/src/session.ts
```

## 실행 경로 요약

```mermaid
flowchart TD
    User[User prompt] --> Store[useConversationStore.sendMessage]
    Store --> Api[api.gemini.startSession/sendMessage]
    Api --> IPC[Electron IPC]
    IPC --> GP[GeminiProcess]
    GP --> Config[Config]
    GP --> Scheduler[Scheduler]
    GP --> Session[LegacyAgentSession]
    Session --> Send[runtime.send]
    Send --> Events[runtime/messageBus events]
    Events --> Emit[GeminiProcess.emit]
    Emit --> UI[gemini:event UI stream]
    Emit --> Archive[raw + normalized archive]
    Archive --> History[History / monitoring panels]
```

## 관찰할 event

| 단계           | 기대 event                | 어디서 확인하는가                                 |
| -------------- | ------------------------- | ------------------------------------------------- |
| session start  | `session:started`         | renderer event log, raw archive                   |
| runtime init   | `system/init`             | raw archive, normalized `sdk.init`                |
| prompt entered | `prompt_submitted`        | raw archive, normalized `prompt.submitted`        |
| model text     | `assistant`               | Chat stream, normalized `assistant.text`          |
| tool request   | `content_block_start`     | tool UI, normalized `tool.use`                    |
| tool result    | `user` with `tool_result` | tool result UI, normalized `tool.result`          |
| permission     | `permission_request`      | permission UI                                     |
| final result   | `result`                  | Chat final message, normalized `result.completed` |
| end            | `session:ended`           | loading state cleared                             |

## Try 프롬프트

```text
Use part8 as a Gemini Desktop execution-monitoring exercise.

Read:
- courseware/books/gemini-runtime-ko/src/part8/ch31.md
- courseware/books/gemini-runtime-ko/src/part8/ch31b.md
- courseware/books/gemini-runtime-ko/src/part8/ch31c.md
- desktop/electron/core/gemini-process.ts
- desktop/src/store/useConversationStore.ts

Task:
Explain how Gemini Desktop starts a Gemini runtime session and visualizes the
live runtime events in Electron.

Return:
[renderer_entry]
[electron_main_runtime_owner]
[core_runtime_assembly]
[runtime_event_mapping]
[visualization_path]
[claim_evidence] as Claim | Evidence | Level | Source
[not_supported_claims]
```

## Claim Evidence 기준

| Claim                                        | Evidence                                                            | Level                 | Source                                                 |
| -------------------------------------------- | ------------------------------------------------------------------- | --------------------- | ------------------------------------------------------ |
| Renderer는 Gemini를 직접 실행하지 않는다.    | `api.gemini.startSession` 또는 `sendMessage`를 호출한다.            | Confirmed from source | `desktop/src/store/useConversationStore.ts:704`, `739` |
| Electron main process가 runtime owner다.     | IPC handler가 `geminiProcess.startSession()`으로 넘긴다.            | Confirmed from source | `desktop/electron/handlers/gemini.ts:13`               |
| Desktop Chat은 core runtime을 직접 조립한다. | `Config`, `Scheduler`, `LegacyAgentSession`을 core에서 import한다.  | Confirmed from source | `desktop/electron/core/gemini-process.ts:11`           |
| 실행 시작점은 `runtime.send()`다.            | `runSessionTurn()` 마지막에 `runtime.send({ message })`를 호출한다. | Confirmed from source | `desktop/electron/core/gemini-process.ts:679`          |
| 화면과 archive는 같은 event를 받는다.        | `emit()`이 `gemini:event`, archive, persistence를 모두 호출한다.    | Confirmed from source | `desktop/electron/core/gemini-process.ts:1023`         |

## Not Supported

다음 주장은 이 장의 근거로는 부족하다.

- Desktop Chat이 `GeminiCliAgent.session().sendStream()`을 직접 호출한다.
- UI 라벨에 SDK라고 쓰여 있으니 SDK class를 직접 썼다.
- tool name 문자열만 있으니 실제 tool result까지 성공했다.
- final answer만 보면 runtime event path를 알 수 있다.

## 요약

part8에서 배워야 할 것은 "Electron이 Gemini를 불렀다"가 아니다.

정확한 구조는 이것이다.

```text
Renderer request
  -> Electron main GeminiProcess
  -> core runtime assembly
  -> runtime event adapter
  -> live UI + archive + normalized monitoring
```

이 구조가 있어야 Steam/desktop/remote 입력이 같은 runtime event 언어로
시각화된다.
