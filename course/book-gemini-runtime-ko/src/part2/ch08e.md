# 8e장: 도구 설명 프롬프트 — Shell, Read, Grep, Agent는 어떻게 행동을 유도하나

> **이 장의 기준**: 이 장은 `Gemini CLI`를 에이전트 런타임의 구성 요소로 읽는다.
> 결론은 이 저장소의 `packages/cli`, `packages/core`, `docs/`, 필요 시
> `packages_dart`에서 확인 가능한 증거에 고정한다.

## Gemini CLI 코드로 읽기

이 장은 도구 설명을 분석하며 Bash, Read, Grep 같은 기본 도구도 사실상 모델용
UX라는 점을 드러냈다.

이 장에서는 기능 이름을 나열하는 데서 멈추지 않고, `Gemini CLI`가 실제로 어떤
파일과 타입으로 문제를 나누는지 따라간다. 공개 코드에서 확인 가능한 답만
`Confirmed`로 다룬다.

## 이 장의 질문

Gemini CLI의 핵심 도구 설명은 모델에게 어떤 작업 습관을 강제하거나 유도하는가?

## 시스템 지도

```mermaid
flowchart LR
    Read[read-file] --> Model
    Grep[grep/ripgrep] --> Model
    Shell[shell] --> Model
    Agent[delegate] --> Model
    Model --> Calls[선택된 tool call]
```

## 코드 앵커

| 앵커          | 위치                                        | 읽을 포인트                                        |
| ------------- | ------------------------------------------- | -------------------------------------------------- |
| 읽기 도구     | `packages/core/src/tools/read-file.ts:47`   | 파일 읽기 표면과 출력 제한을 확인한다.             |
| 검색 도구     | `packages/core/src/tools/grep.ts:46`        | 검색 도구가 어떤 입력을 기대하는지 확인한다.       |
| 셸 도구       | `packages/core/src/tools/shell.ts:59`       | 명령 실행의 설명, 확인, sandbox 연동을 본다.       |
| 에이전트 도구 | `packages/core/src/agents/agent-tool.ts:40` | 서브에이전트 위임이 일반 도구로 노출되는 지점이다. |

## 런타임 의미

모델은 “파일을 읽어라”라는 추상 행동을 하지 않는다. `read-file`, `grep`,
`shell`, `agent` 중 하나를 선택한다. 각 도구의 설명과 스키마가 작업 전략을
유도하므로, 도구 설명의 작은 변화도 모델의 탐색 방식에 영향을 준다.

## 강좌 확장: 직접 따라 읽기

- 네 핵심 도구 파일의 declaration/description을 나란히 비교한다.
- `shell.ts`에서 확인 요청 메시지가 어떤 정보로 만들어지는지 본다.
- `agent-tool.ts`에서 delegate tool이 일반 도구와 다른 점을 적는다.

## 빌더 관점

도구 설명은 모델의 습관을 설계한다. 읽기, 검색, 실행, 위임 도구의 설명은 서로
역할이 겹치지 않도록 작성되어야 한다.

## 요약

- `Confirmed`: 위 코드 앵커의 파일과 위치에서 직접 확인 가능한 구조를 기준으로
  읽는다.
- `Observed`: 관련 `docs/` 문서는 사용자에게 약속된 의미를 확인하는 보조 증거로
  쓴다.
- `Inferred`: 런타임 구조 해석은 설계 패턴을 뽑기 위한 관점이며, 코드 앵커와
  분리해서 다룬다.
