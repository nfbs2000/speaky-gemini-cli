# 23b장: 기능 플래그의 생명주기 — 실험에서 기본값까지

> **이 장의 기준**: 이 장은 `Gemini CLI`를 에이전트 런타임의 구성 요소로 읽는다.
> 결론은 이 저장소의 `packages/cli`, `packages/core`, `docs/`, 필요 시
> `packages_dart`에서 확인 가능한 증거에 고정한다.

## Gemini CLI 코드로 읽기

이 장의 feature flag lifecycle을 Gemini CLI의 preview/nightly 문서와 experiments
코드에 맞춘다.

이 장에서는 기능 이름을 나열하는 데서 멈추지 않고, `Gemini CLI`가 실제로 어떤
파일과 타입으로 문제를 나누는지 따라간다. 공개 코드에서 확인 가능한 답만
`Confirmed`로 다룬다.

## 이 장의 질문

Gemini CLI의 실험 기능은 어떻게 preview, nightly, 설정 기본값, 제거 단계로
이동하는가?

## 시스템 지도

```mermaid
flowchart LR
    Flag[experimental flag] --> Preview[preview changelog]
    Preview --> Default[settings default]
    Default --> Docs[docs]
    Docs --> Removal[cleanup]
```

## 코드 앵커

| 앵커                | 위치                                                                    | 읽을 포인트                        |
| ------------------- | ----------------------------------------------------------------------- | ---------------------------------- |
| preview changelog   | `docs/changelogs/preview.md:5`                                          | preview 기능 변화의 공개 기록이다. |
| latest changelog    | `docs/changelogs/latest.md:12`                                          | 정식 릴리스 변화의 공개 기록이다.  |
| experiments local   | `packages/core/src/code_assist/experiments/experiments_local.test.ts:7` | 로컬 실험 처리 테스트다.           |
| settings validation | `packages/cli/src/config/settings-validation.ts:275`                    | 실험 설정의 유효성 검증 표면이다.  |

## 런타임 의미

실험 기능은 코드에 남아 있는 플래그만 보면 반쪽이다. changelog, docs, settings
default, validation이 함께 움직일 때 실험이 제품 기능으로 승격되었는지 판단할 수
있다.

## 강좌 확장: 직접 따라 읽기

- preview와 latest changelog에서 같은 기능명이 반복되는지 찾는다.
- 실험 설정이 schema에만 있고 문서에 없는 경우를 표시한다.
- 제거된 플래그를 찾을 때 테스트와 문서가 함께 정리되었는지 확인한다.

## 빌더 관점

기능 플래그의 생명주기는 코드 검색보다 릴리스 문서와 설정 schema를 함께 봐야
보인다.

## 요약

- `Confirmed`: 위 코드 앵커의 파일과 위치에서 직접 확인 가능한 구조를 기준으로
  읽는다.
- `Observed`: 관련 `docs/` 문서는 사용자에게 약속된 의미를 확인하는 보조 증거로
  쓴다.
- `Inferred`: 런타임 구조 해석은 설계 패턴을 뽑기 위한 관점이며, 코드 앵커와
  분리해서 다룬다.
