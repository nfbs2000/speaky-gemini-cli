# 8c장: 정적 시스템 프롬프트 — 기본 성격과 작업 규칙

> **이 장의 기준**: 이 장은 `Gemini CLI`를 에이전트 런타임의 구성 요소로 읽는다.
> 결론은 이 저장소의 `packages/cli`, `packages/core`, `docs/`, 필요 시
> `packages_dart`에서 확인 가능한 증거에 고정한다.

## Gemini CLI 코드로 읽기

에이전트 런타임 구조적 `prompts.ts` 분석은 정적 프롬프트가 제품의 기본 인격과
작업 규칙을 담당한다는 사실을 보여 줬다.

이 장에서는 기능 이름을 나열하는 데서 멈추지 않고, `Gemini CLI`가 실제로 어떤
파일과 타입으로 문제를 나누는지 따라간다. 공개 코드에서 확인 가능한 답만
`Confirmed`로 다룬다.

## 이 장의 질문

Gemini CLI에서 정적 프롬프트 조각은 어디에 있고, 동적 상태와 어떻게 합쳐지는가?

## 시스템 지도

```mermaid
flowchart LR
    Static[snippets.ts / prompts.ts] --> Provider[PromptProvider]
    Dynamic[mode/tools/skills] --> Provider
    Provider --> System[System prompt]
    System --> Chat[GeminiChat]
```

## 코드 앵커

| 앵커               | 위치                                              | 읽을 포인트                                             |
| ------------------ | ------------------------------------------------- | ------------------------------------------------------- |
| legacy prompt 함수 | `packages/core/src/core/prompts.ts:23`            | 정적 프롬프트 진입 함수와 압축 프롬프트를 제공한다.     |
| 스니펫 모듈        | `packages/core/src/prompts/snippets.ts:43`        | 정적 지침을 여러 조각으로 나눈다.                       |
| legacy snippets    | `packages/core/src/prompts/snippets.legacy.ts:33` | 이전 방식과 신규 provider 방식의 흔적을 비교할 수 있다. |
| 프롬프트 테스트    | `packages/core/src/core/prompts.test.ts:7`        | 정적 프롬프트의 회귀 방지 표면이다.                     |

## 런타임 의미

정적 프롬프트는 제품의 “항상성”을 만든다. 동적 상태가 매 턴 달라지더라도 기본
작업 규칙, 말투, 도구 사용 원칙은 안정적이어야 한다. Gemini CLI는 이 정적 조각을
provider가 현재 상태와 합성하게 만들어 변경 범위를 좁힌다.

## 강좌 확장: 직접 따라 읽기

- `snippets.ts`와 `snippets.legacy.ts`를 비교해 어떤 지침이 유지되고 어떤 것이
  이동했는지 본다.
- `prompts.test.ts`의 snapshot을 확인해 프롬프트 변경이 테스트로 잡히는지
  살핀다.
- `GEMINI_SYSTEM_MD` override가 정적 프롬프트를 어떻게 대체하는지 추적한다.

## 빌더 관점

정적 프롬프트는 모델의 기본 운영 규약이다. 이 규약을 동적 상태 주입과 분리해야
프롬프트 변경의 blast radius를 통제할 수 있다.

## 요약

- `Confirmed`: 위 코드 앵커의 파일과 위치에서 직접 확인 가능한 구조를 기준으로
  읽는다.
- `Observed`: 관련 `docs/` 문서는 사용자에게 약속된 의미를 확인하는 보조 증거로
  쓴다.
- `Inferred`: 런타임 구조 해석은 설계 패턴을 뽑기 위한 관점이며, 코드 앵커와
  분리해서 다룬다.
