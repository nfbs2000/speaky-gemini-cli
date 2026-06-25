# 20b장: 팀과 멀티프로세스 협업

> **이 장의 기준**: 이 장은 `Gemini CLI`를 에이전트 런타임의 구성 요소로 읽는다.
> 결론은 이 저장소의 `packages/cli`, `packages/core`, `docs/`, 필요 시
> `packages_dart`에서 확인 가능한 증거에 고정한다.

## Gemini CLI 코드로 읽기

이 장은 Gemini CLI의 agent session, A2A, remote agent로 해석한다.

이 장에서는 기능 이름을 나열하는 데서 멈추지 않고, `Gemini CLI`가 실제로 어떤
파일과 타입으로 문제를 나누는지 따라간다. 공개 코드에서 확인 가능한 답만
`Confirmed`로 다룬다.

## 이 장의 질문

여러 에이전트가 동시에 작업할 때 Gemini CLI는 어떤 프로토콜과 세션 경계를
제공하는가?

## 시스템 지도

```mermaid
flowchart LR
    Main[main session] --> AgentSession[agent session]
    AgentSession --> LocalExecutor[LocalAgentExecutor]
    AgentSession --> A2A[A2A client]
    A2A --> Remote[remote agent]
```

## 코드 앵커

| 앵커              | 위치                                                | 읽을 포인트                                       |
| ----------------- | --------------------------------------------------- | ------------------------------------------------- |
| agent session     | `packages/core/src/agent/agent-session.ts:18`       | agent session abstraction을 확인한다.             |
| local executor    | `packages/core/src/agents/local-executor.ts:115`    | 로컬 에이전트 루프의 독립 실행기다.               |
| A2A client        | `packages/core/src/agents/a2a-client-manager.ts:52` | remote agent와 통신하는 클라이언트 관리 계층이다. |
| remote agent docs | `docs/core/remote-agents.md:3`                      | 공식 remote agent 모델을 확인한다.                |

## 런타임 의미

팀 협업의 핵심은 여러 모델을 부르는 것이 아니라 세션 경계와 결과 재조립이다.
Gemini CLI는 local executor와 A2A client를 분리해 같은 agent 개념이 로컬/원격
양쪽에 걸치게 한다.

## 강좌 확장: 직접 따라 읽기

- `A2AResultReassembler`가 remote result를 어떻게 합치는지 본다.
- `LocalAgentExecutor`에서 tool declaration이 중복 없이 준비되는 테스트를
  찾는다.
- `docs/core/subagents.md`와 `docs/core/remote-agents.md`의 사용자 mental
  model을 비교한다.

## 빌더 관점

멀티에이전트는 병렬 호출보다 프로토콜 호환성과 결과 수렴이 어렵다.

## 요약

- `Confirmed`: 위 코드 앵커의 파일과 위치에서 직접 확인 가능한 구조를 기준으로
  읽는다.
- `Observed`: 관련 `docs/` 문서는 사용자에게 약속된 의미를 확인하는 보조 증거로
  쓴다.
- `Inferred`: 런타임 구조 해석은 설계 패턴을 뽑기 위한 관점이며, 코드 앵커와
  분리해서 다룬다.
