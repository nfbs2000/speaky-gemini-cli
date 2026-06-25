# 8d장: 동적 프롬프트 레이어 — 세션, 메모리, 스킬, MCP가 뒤에 붙는 법

> **이 장의 기준**: 이 장은 `Gemini CLI`를 에이전트 런타임의 구성 요소로 읽는다.
> 결론은 이 저장소의 `packages/cli`, `packages/core`, `docs/`, 필요 시
> `packages_dart`에서 확인 가능한 증거에 고정한다.

## Gemini CLI 코드로 읽기

이 장은 정적 프롬프트 뒤에 붙는 동적 레이어를 추적한다. Gemini CLI에서도 이
레이어가 실제 행동 차이를 만든다.

이 장에서는 기능 이름을 나열하는 데서 멈추지 않고, `Gemini CLI`가 실제로 어떤
파일과 타입으로 문제를 나누는지 따라간다. 공개 코드에서 확인 가능한 답만
`Confirmed`로 다룬다.

## 이 장의 질문

Gemini CLI는 현재 세션 상태를 어떤 순서와 형태로 시스템 프롬프트에 투영하는가?

## 시스템 지도

```mermaid
flowchart LR
    Memory[GEMINI.md] --> Prompt
    Skills[active skills] --> Prompt
    Agents[agent registry] --> Prompt
    Tools[tool declarations] --> Prompt
    MCP[MCP prompts/resources] --> Prompt
    Prompt --> Model
```

## 코드 앵커

| 앵커            | 위치                                                   | 읽을 포인트                                     |
| --------------- | ------------------------------------------------------ | ----------------------------------------------- |
| 동적 provider   | `packages/core/src/prompts/promptProvider.ts:43`       | 동적 상태를 읽어 최종 시스템 프롬프트를 만든다. |
| MCP 프롬프트    | `packages/core/src/prompts/mcp-prompts.ts:10`          | MCP 서버가 제공하는 prompt 표면을 연결한다.     |
| 메모리 컨텍스트 | `packages/core/src/context/memoryContextManager.ts:22` | 계층형 메모리가 프롬프트 재료가 되는 경로다.    |
| 스킬 매니저     | `packages/core/src/skills/skillManager.ts:17`          | 활성 skill metadata가 동적 지침으로 들어간다.   |

## 런타임 의미

동적 프롬프트 레이어는 “현재 이 세션에서 무엇을 알고 무엇을 할 수 있는가”를
모델에게 전달한다. 같은 Gemini CLI라도 활성 스킬, MCP 서버, 메모리 파일, 승인
모드가 다르면 사실상 다른 에이전트처럼 행동한다.

## 강좌 확장: 직접 따라 읽기

- `promptProvider.ts`에서 active skill, allowed tools, plan file이 프롬프트에
  들어가는 지점을 찾는다.
- `mcp-prompts.ts`와 `resource-registry.ts`를 연결해 MCP가 프롬프트와 자원을
  어떻게 확장하는지 본다.
- `memoryContextManager.ts`에서 계층형 메모리 문자열이 어디서 만들어지는지
  확인한다.

## 빌더 관점

동적 프롬프트는 세션의 현재 능력표다. 이를 명시적으로 관리해야 디버깅할 때 “왜
이 세션에서는 다르게 행동했는가”를 설명할 수 있다.

## 요약

- `Confirmed`: 위 코드 앵커의 파일과 위치에서 직접 확인 가능한 구조를 기준으로
  읽는다.
- `Observed`: 관련 `docs/` 문서는 사용자에게 약속된 의미를 확인하는 보조 증거로
  쓴다.
- `Inferred`: 런타임 구조 해석은 설계 패턴을 뽑기 위한 관점이며, 코드 앵커와
  분리해서 다룬다.
