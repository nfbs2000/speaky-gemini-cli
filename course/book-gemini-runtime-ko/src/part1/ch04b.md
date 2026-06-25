# 4b장: 플랜 모드 — 뛰기 전에 살펴보기

> **이 장의 기준**: 이 장은 `Gemini CLI`를 에이전트 런타임의 구성 요소로 읽는다.
> 결론은 이 저장소의 `packages/cli`, `packages/core`, `docs/`, 필요 시
> `packages_dart`에서 확인 가능한 증거에 고정한다.

## Gemini CLI 코드로 읽기

이 장의 계획 모드 해석은 “행동 억제”와 “모델 사고 프레임 재설정”을 함께 보게
만든다.

이 장에서는 기능 이름을 나열하는 데서 멈추지 않고, `Gemini CLI`가 실제로 어떤
파일과 타입으로 문제를 나누는지 따라간다. 공개 코드에서 확인 가능한 답만
`Confirmed`로 다룬다.

## 이 장의 질문

Gemini CLI에서 Plan Mode는 정책만 바꾸는가, 아니면 프롬프트와 도구 표면까지
바꾸는가?

## 시스템 지도

```mermaid
flowchart LR
    User[/plan] --> Mode[ApprovalMode.PLAN]
    Mode --> Policy[read-only policy]
    Mode --> Prompt[planningWorkflow]
    Prompt --> Model[계획 중심 응답]
    Policy --> Tools[허용 도구 제한]
```

## 코드 앵커

| 앵커           | 위치                                              | 읽을 포인트                                                        |
| -------------- | ------------------------------------------------- | ------------------------------------------------------------------ |
| 승인 모드 타입 | `packages/core/src/policy/types.ts:48`            | PLAN, DEFAULT, AUTO_EDIT, YOLO의 순서를 확인한다.                  |
| Plan Mode 도구 | `packages/core/src/tools/enter-plan-mode.ts:25`   | 모델이 플랜 모드로 전환하는 도구 표면이다.                         |
| 프롬프트 분기  | `packages/core/src/prompts/promptProvider.ts:197` | 정책 변경이 시스템 프롬프트 변화로도 반영되는 지점이다.            |
| 공식 문서      | `docs/cli/plan-mode.md:1`                         | 사용자에게 설명되는 read-only architecting 의미와 구현을 대조한다. |

## 런타임 의미

Plan Mode는 단순히 쓰기 도구를 막는 스위치가 아니다. `ApprovalMode.PLAN`은 정책
엔진에서 결정에 영향을 주고, `PromptProvider`는 planning workflow를 켠다. 즉
런타임은 실제 행동을 제한하고, 모델에게도 지금은 설계 단계라는 역할을 다시 알려
준다.

## 강좌 확장: 직접 따라 읽기

- `enter-plan-mode.ts`와 `exit-plan-mode.ts`를 나란히 열어 모드 전환이 도구로
  표현되는 이유를 확인한다.
- `promptProvider.ts`에서 plan mode일 때 렌더링되는 섹션을 찾는다.
- `docs/cli/plan-mode.md`와 정책 TOML 파일
  `packages/core/src/policy/policies/plan.toml`을 비교한다.

## 빌더 관점

좋은 플랜 모드는 UI 기능이 아니라 이중 제어면이다. 정책은 실제 쓰기를 막고,
프롬프트는 모델의 행동 목표를 바꾼다.

## 요약

- `Confirmed`: 위 코드 앵커의 파일과 위치에서 직접 확인 가능한 구조를 기준으로
  읽는다.
- `Observed`: 관련 `docs/` 문서는 사용자에게 약속된 의미를 확인하는 보조 증거로
  쓴다.
- `Inferred`: 런타임 구조 해석은 설계 패턴을 뽑기 위한 관점이며, 코드 앵커와
  분리해서 다룬다.
