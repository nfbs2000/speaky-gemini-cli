# 8f장: 권한/분류기 프롬프트 — 자동 승인과 deny 규칙의 숨은 제어 평면

> **이 장의 기준**: 이 장은 `Gemini CLI`를 에이전트 런타임의 구성 요소로 읽는다.
> 결론은 이 저장소의 `packages/cli`, `packages/core`, `docs/`, 필요 시
> `packages_dart`에서 확인 가능한 증거에 고정한다.

## Gemini CLI 코드로 읽기

이 장은 권한 판단에도 프롬프트와 분류기가 숨어 있다는 점을 추적한다. Gemini
CLI에서는 모델 라우팅 분류기와 정책 규칙이 이 역할을 나눠 갖는다.

이 장에서는 기능 이름을 나열하는 데서 멈추지 않고, `Gemini CLI`가 실제로 어떤
파일과 타입으로 문제를 나누는지 따라간다. 공개 코드에서 확인 가능한 답만
`Confirmed`로 다룬다.

## 이 장의 질문

Gemini CLI는 자동 승인, 위험 명령, 모델 분류를 어떤 제어면으로 처리하는가?

## 시스템 지도

```mermaid
flowchart LR
    Command[Shell command] --> Safety[commandSafety]
    Safety --> Policy[PolicyEngine]
    Request[User request] --> Classifier[Routing classifier]
    Policy --> Decision[ALLOW/ASK/DENY]
    Classifier --> Model[model choice]
```

## 코드 앵커

| 앵커            | 위치                                                                     | 읽을 포인트                                                |
| --------------- | ------------------------------------------------------------------------ | ---------------------------------------------------------- |
| 명령 안전성     | `packages/core/src/sandbox/utils/commandSafety.ts:426`                   | 위험 명령 판정이 문자열 프롬프트가 아니라 코드로 존재한다. |
| 정책 판정       | `packages/core/src/policy/policy-engine.ts:343`                          | 도구 호출과 argsPattern, 승인 모드가 결합되는 지점이다.    |
| 분류기 프롬프트 | `packages/core/src/routing/strategies/classifierStrategy.ts:34`          | 작업 복잡도 분류 자체가 별도 프롬프트로 구현된다.          |
| 숫자 분류기     | `packages/core/src/routing/strategies/numericalClassifierStrategy.ts:44` | 분류 결과를 연속 점수로 바꾸는 대안이다.                   |

## 런타임 의미

Gemini CLI는 위험한 행동을 모델의 선의에 맡기지 않는다. 명령 안전성은 코드와
정책으로 판정하고, 모델 선택은 별도 classifier prompt로 처리한다. 이 분리는 안전
판단과 품질/비용 판단을 섞지 않게 해 준다.

## 강좌 확장: 직접 따라 읽기

- `commandSafety.ts`에서 known safe와 dangerous 판정 함수를 비교한다.
- `policy-engine.ts`에서 YOLO 모드에서도 위험 명령이 어떻게 처리되는지 본다.
- 두 classifier strategy의 prompt를 읽고 모델 라우팅이 왜 일반 대화와 분리되어야
  하는지 정리한다.

## 빌더 관점

분류 프롬프트는 보안 정책이 아니다. 분류는 라우팅을 돕고, 정책은 실행을
제한한다. 둘을 분리해야 제어면이 명확해진다.

## 요약

- `Confirmed`: 위 코드 앵커의 파일과 위치에서 직접 확인 가능한 구조를 기준으로
  읽는다.
- `Observed`: 관련 `docs/` 문서는 사용자에게 약속된 의미를 확인하는 보조 증거로
  쓴다.
- `Inferred`: 런타임 구조 해석은 설계 패턴을 뽑기 위한 관점이며, 코드 앵커와
  분리해서 다룬다.
