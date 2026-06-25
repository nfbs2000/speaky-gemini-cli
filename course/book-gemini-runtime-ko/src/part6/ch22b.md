# 22b장: Extensions 시스템 — 패키징에서 마켓플레이스 확장까지

> **이 장의 기준**: 이 장은 `Gemini CLI`를 에이전트 런타임의 구성 요소로 읽는다.
> 결론은 이 저장소의 `packages/cli`, `packages/core`, `docs/`, 필요 시
> `packages_dart`에서 확인 가능한 증거에 고정한다.

## Gemini CLI 코드로 읽기

이 장은 Gemini CLI의 extensions, MCP, hooks, skills bundle 구조로 번역한다.

이 장에서는 기능 이름을 나열하는 데서 멈추지 않고, `Gemini CLI`가 실제로 어떤
파일과 타입으로 문제를 나누는지 따라간다. 공개 코드에서 확인 가능한 답만
`Confirmed`로 다룬다.

## 이 장의 질문

Gemini CLI extension은 어떤 자산을 함께 싣고, 어떻게 설치/활성화되는가?

## 시스템 지도

```mermaid
flowchart LR
    Extension[extension package] --> Manager[ExtensionManager]
    Manager --> Skills[skills]
    Manager --> Hooks[hooks]
    Manager --> MCP[MCP config]
    Manager --> Commands[slash commands]
```

## 코드 앵커

| 앵커              | 위치                                                 | 읽을 포인트                                |
| ----------------- | ---------------------------------------------------- | ------------------------------------------ |
| extension manager | `packages/cli/src/config/extension-manager.ts:103`   | extension 설치/활성/설정의 중심이다.       |
| install command   | `packages/cli/src/commands/extensions/install.ts:43` | 사용자 설치 흐름이다.                      |
| extension schema  | `packages/cli/src/config/extension.ts:24`            | extension manifest와 설정 타입을 확인한다. |
| extension docs    | `docs/extensions/index.md:1`                         | 공식 extension 모델이다.                   |

## 런타임 의미

Extension은 skill 하나가 아니라 여러 확장 자산을 묶는 배포 단위다. Gemini CLI는
extension manager를 통해 skills, hooks, MCP 설정, commands를 사용자 scope와
enablement 상태에 맞춰 hydrate한다.

## 강좌 확장: 직접 따라 읽기

- `extension-manager.ts`에서 hydrate 단계가 어떤 자산을 읽는지 표시한다.
- `docs/extensions/writing-extensions.md`의 manifest 예제를 실제 타입과
  비교한다.
- extension이 policy나 trusted folder와 충돌할 수 있는 지점을 찾는다.

## 빌더 관점

Plugin/extension 시스템은 기능 추가보다 신뢰와 패키징 문제가 더 크다.

## 요약

- `Confirmed`: 위 코드 앵커의 파일과 위치에서 직접 확인 가능한 구조를 기준으로
  읽는다.
- `Observed`: 관련 `docs/` 문서는 사용자에게 약속된 의미를 확인하는 보조 증거로
  쓴다.
- `Inferred`: 런타임 구조 해석은 설계 패턴을 뽑기 위한 관점이며, 코드 앵커와
  분리해서 다룬다.
