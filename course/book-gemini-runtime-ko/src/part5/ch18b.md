# 18b장: 샌드박스 시스템 — Seatbelt에서 Bubblewrap까지

> **이 장의 기준**: 이 장은 `Gemini CLI`를 에이전트 런타임의 구성 요소로 읽는다.
> 결론은 이 저장소의 `packages/cli`, `packages/core`, `docs/`, 필요 시
> `packages_dart`에서 확인 가능한 증거에 고정한다.

## Gemini CLI 코드로 읽기

구조적 sandbox 장을 Gemini CLI의 macOS Seatbelt, Linux bubblewrap, Windows
sandbox manager로 번역한다.

이 장에서는 기능 이름을 나열하는 데서 멈추지 않고, `Gemini CLI`가 실제로 어떤
파일과 타입으로 문제를 나누는지 따라간다. 공개 코드에서 확인 가능한 답만
`Confirmed`로 다룬다.

## 이 장의 질문

Gemini CLI는 플랫폼별 sandbox를 어떤 공통 인터페이스로 묶는가?

## 시스템 지도

```mermaid
flowchart LR
    CLI[loadSandboxConfig] --> Manager[SandboxManager]
    Manager --> Mac[MacOsSandboxManager]
    Manager --> Linux[LinuxSandboxManager]
    Manager --> Windows[WindowsSandboxManager]
    Policy --> Permissions[SandboxPermissions]
```

## 코드 앵커

| 앵커            | 위치                                                            | 읽을 포인트                                |
| --------------- | --------------------------------------------------------------- | ------------------------------------------ |
| sandbox config  | `packages/cli/src/config/sandboxConfig.ts:126`                  | CLI 설정에서 sandbox 실행 방식을 결정한다. |
| macOS manager   | `packages/core/src/sandbox/macos/MacOsSandboxManager.ts:46`     | Seatbelt 기반 구현이다.                    |
| Linux manager   | `packages/core/src/sandbox/linux/LinuxSandboxManager.ts:144`    | bubblewrap 기반 구현이다.                  |
| Windows manager | `packages/core/src/sandbox/windows/WindowsSandboxManager.ts:61` | Windows용 실행 격리 구현이다.              |

## 런타임 의미

Sandbox는 하나의 플래그가 아니라 플랫폼별 실행 전략이다. Gemini CLI는 설정과
policy permission을 공통 의미로 유지하면서 실제 격리는 OS별 manager에 맡긴다.

## 강좌 확장: 직접 따라 읽기

- 각 manager가 구현하는 public method를 비교한다.
- `seatbeltArgsBuilder.ts`와 `bwrapArgsBuilder.ts`에서 allow path가 표현되는
  방식을 비교한다.
- `sandbox.md`의 사용자 옵션이 실제 `loadSandboxConfig()`로 어떻게 들어가는지
  추적한다.

## 빌더 관점

멀티플랫폼 sandbox는 “동일한 구현”이 아니라 “동일한 의미론”을 유지하는 문제다.

## 요약

- `Confirmed`: 위 코드 앵커의 파일과 위치에서 직접 확인 가능한 구조를 기준으로
  읽는다.
- `Observed`: 관련 `docs/` 문서는 사용자에게 약속된 의미를 확인하는 보조 증거로
  쓴다.
- `Inferred`: 런타임 구조 해석은 설계 패턴을 뽑기 위한 관점이며, 코드 앵커와
  분리해서 다룬다.
