# 6b장: API 통신 계층 — 재시도, 스트리밍, 성능 저하 대응

> **이 장의 기준**: 이 장은 `Gemini CLI`를 에이전트 런타임의 구성 요소로 읽는다.
> 결론은 이 저장소의 `packages/cli`, `packages/core`, `docs/`, 필요 시
> `packages_dart`에서 확인 가능한 증거에 고정한다.

## Gemini CLI 코드로 읽기

이 장은 모델 API 호출을 단일 HTTP 요청으로 보지 않고 재시도, fallback,
streaming, quota, auth가 걸린 통신 계층으로 해석했다.

이 장에서는 기능 이름을 나열하는 데서 멈추지 않고, `Gemini CLI`가 실제로 어떤
파일과 타입으로 문제를 나누는지 따라간다. 공개 코드에서 확인 가능한 답만
`Confirmed`로 다룬다.

## 이 장의 질문

Gemini CLI의 모델 호출 계층은 실패와 성능 저하를 어떻게 흡수하는가?

## 시스템 지도

```mermaid
flowchart LR
    Client[GeminiClient] --> Generator[ContentGenerator]
    Generator --> Chat[GeminiChat]
    Chat --> Retry[retry / network handling]
    Generator --> Fallback[Fallback handler]
    Generator --> Telemetry[metrics/logging]
```

## 코드 앵커

| 앵커          | 위치                                            | 읽을 포인트                                         |
| ------------- | ----------------------------------------------- | --------------------------------------------------- |
| 콘텐츠 생성기 | `packages/core/src/core/contentGenerator.ts:35` | 모델 provider와 클라이언트 사이의 추상화다.         |
| GeminiChat    | `packages/core/src/core/geminiChat.ts:245`      | 스트리밍, 히스토리, 요청/응답 경계가 모이는 객체다. |
| 재시도 유틸   | `packages/core/src/utils/retry.ts:19`           | 일시 실패를 정책화하는 범용 재시도 계층이다.        |
| fallback 처리 | `packages/core/src/fallback/handler.ts:23`      | 모델 또는 요청 실패 시 대체 경로를 다룬다.          |

## 런타임 의미

실전 에이전트에서 API 호출은 항상 불완전하다. 네트워크, quota, auth, 모델
availability, streaming chunk 오류가 모두 발생한다. Gemini CLI는
`GeminiClient`가 직접 모든 실패를 처리하지 않도록 content generator, chat,
fallback, retry 유틸로 경계를 나눈다.

## 강좌 확장: 직접 따라 읽기

- `geminiChat_network_retry.test.ts`를 읽고 어떤 오류가 재시도 대상인지
  확인한다.
- `packages/core/src/fallback/handler.ts`에서 fallback이 사용자 경험에 어떻게
  표현되는지 본다.
- `packages/core/src/telemetry/metrics.ts`에서 API request phase 관련 metric을
  찾아 통신 계층 관측 지점을 적는다.

## 빌더 관점

모델 호출 계층은 API wrapper가 아니라 장애 흡수층이다. 이를 분리해야 상위
에이전트 루프가 네트워크 세부사항에 오염되지 않는다.

## 요약

- `Confirmed`: 위 코드 앵커의 파일과 위치에서 직접 확인 가능한 구조를 기준으로
  읽는다.
- `Observed`: 관련 `docs/` 문서는 사용자에게 약속된 의미를 확인하는 보조 증거로
  쓴다.
- `Inferred`: 런타임 구조 해석은 설계 패턴을 뽑기 위한 관점이며, 코드 앵커와
  분리해서 다룬다.
