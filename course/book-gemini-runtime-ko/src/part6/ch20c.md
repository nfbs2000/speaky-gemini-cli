# 20c장: 원격 멀티 에이전트 계획 수립

> **이 장의 기준**: 이 장은 `Gemini CLI`를 에이전트 런타임의 구성 요소로 읽는다.
> 결론은 이 저장소의 `packages/cli`, `packages/core`, `docs/`, 필요 시
> `packages_dart`에서 확인 가능한 증거에 고정한다.

## Gemini CLI 코드로 읽기

이 장은 Gemini CLI의 remote agents, A2A server, task event loop를 기준으로 원격
멀티 에이전트 계획 수립을 읽는다.

이 장에서는 기능 이름을 나열하는 데서 멈추지 않고, `Gemini CLI`가 실제로 어떤
파일과 타입으로 문제를 나누는지 따라간다. 공개 코드에서 확인 가능한 답만
`Confirmed`로 다룬다.

## 이 장의 질문

Gemini CLI 생태계에서 원격 agent 계획은 어떤 서버/클라이언트 경계로 확장되는가?

## 시스템 지도

```mermaid
flowchart LR
    CLI[Gemini CLI] --> A2AClient[A2AClientManager]
    A2AClient --> Server[a2a-server]
    Server --> Task[Task executor]
    Task --> Events[event stream]
```

## 코드 앵커

| 앵커              | 위치                                               | 읽을 포인트                            |
| ----------------- | -------------------------------------------------- | -------------------------------------- |
| remote invocation | `packages/core/src/agents/remote-invocation.ts:41` | 원격 agent 호출의 tool invocation이다. |
| A2A server        | `packages/a2a-server/src/http/server.ts:1`         | 원격 agent 서버 표면이다.              |
| task executor     | `packages/a2a-server/src/agent/executor.ts:84`     | 서버 쪽 task 실행 경계다.              |
| task model        | `packages/a2a-server/src/agent/task.ts:72`         | 원격 실행 상태를 task로 표현한다.      |

## 런타임 의미

Gemini CLI의 원격 에이전트 설계는 로컬 subagent를 네트워크 너머로 확장한다.
핵심은 모델이 다른 곳에 있다는 점이 아니라 task state, auth, result reassembly를
프로토콜로 고정한다는 점이다.

## 강좌 확장: 직접 따라 읽기

- `remote-invocation.ts`에서 호출 실패가 어떻게 사용자 메시지로 바뀌는지 본다.
- `packages/a2a-server/src/http/app.ts`에서 서버가 노출하는 endpoint를 확인한다.
- 원격 계획 수립에서 필요한 상태: task id, context id, auth, terminal state를
  표로 만든다.

## 빌더 관점

원격 멀티에이전트는 prompt 문제가 아니라 프로토콜과 상태 관리 문제다.

## 요약

- `Confirmed`: 위 코드 앵커의 파일과 위치에서 직접 확인 가능한 구조를 기준으로
  읽는다.
- `Observed`: 관련 `docs/` 문서는 사용자에게 약속된 의미를 확인하는 보조 증거로
  쓴다.
- `Inferred`: 런타임 구조 해석은 설계 패턴을 뽑기 위한 관점이며, 코드 앵커와
  분리해서 다룬다.
