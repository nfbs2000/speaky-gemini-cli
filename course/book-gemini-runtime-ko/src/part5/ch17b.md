# 17b장: 프롬프트 인젝션 방어 — 입력 정제에서 심층 방어까지

> **이 장의 기준**: 이 장은 `Gemini CLI`를 에이전트 런타임의 구성 요소로 읽는다.
> 결론은 이 저장소의 `packages/cli`, `packages/core`, `docs/`, 필요 시
> `packages_dart`에서 확인 가능한 증거에 고정한다.

## Gemini CLI 코드로 읽기

이 장의 프롬프트 인젝션 방어 장을 Gemini CLI의 ignore, trusted folder,
environment sanitization, policy로 번역한다.

이 장에서는 기능 이름을 나열하는 데서 멈추지 않고, `Gemini CLI`가 실제로 어떤
파일과 타입으로 문제를 나누는지 따라간다. 공개 코드에서 확인 가능한 답만
`Confirmed`로 다룬다.

## 이 장의 질문

Gemini CLI는 외부 텍스트와 프로젝트 파일이 모델 지침으로 오염되는 것을 어떻게
줄이는가?

## 시스템 지도

```mermaid
flowchart LR
    File[project files] --> Ignore[.geminiignore]
    Folder[folder] --> Trust[trusted folders]
    Env[environment] --> Sanitize[environmentSanitization]
    Command[tool call] --> Policy[PolicyEngine]
```

## 코드 앵커

| 앵커            | 위치                                                      | 읽을 포인트                                |
| --------------- | --------------------------------------------------------- | ------------------------------------------ |
| ignore parser   | `packages/core/src/utils/ignoreFileParser.ts:13`          | 무시 파일을 읽어 컨텍스트 유입을 제한한다. |
| trusted folders | `packages/cli/src/config/trustedFolders.ts:27`            | 프로젝트 신뢰 상태를 별도 저장한다.        |
| 환경 정제       | `packages/core/src/services/environmentSanitization.ts:7` | 민감하거나 불필요한 환경 변수를 제거한다.  |
| trusted 문서    | `docs/cli/trusted-folders.md:35`                          | 신뢰 경계의 사용자 설명이다.               |

## 런타임 의미

프롬프트 인젝션 방어는 “모델에게 속지 말라고 말하기”만으로는 부족하다. Gemini
CLI는 파일 유입, 폴더 신뢰, 환경 변수, 정책 실행을 서로 다른 방어층으로 둔다.

## 강좌 확장: 직접 따라 읽기

- `.geminiignore` 문서를 읽고 컨텍스트 유입 제한을 확인한다.
- trusted folder 설정이 UI/정책과 어떻게 연결되는지 찾는다.
- 환경 변수가 hook이나 tool에 노출되는 경계를 정리한다.

## 빌더 관점

인젝션 방어는 프롬프트 문구가 아니라 입력 경계 설계다.

## 요약

- `Confirmed`: 위 코드 앵커의 파일과 위치에서 직접 확인 가능한 구조를 기준으로
  읽는다.
- `Observed`: 관련 `docs/` 문서는 사용자에게 약속된 의미를 확인하는 보조 증거로
  쓴다.
- `Inferred`: 런타임 구조 해석은 설계 패턴을 뽑기 위한 관점이며, 코드 앵커와
  분리해서 다룬다.
