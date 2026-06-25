# 부록 C: 용어집

| 용어                | 의미                                                                         |
| ------------------- | ---------------------------------------------------------------------------- |
| `하니스`            | 모델 호출 전후에 프롬프트, 도구, 정책, 컨텍스트, telemetry를 묶는 실행 환경. |
| `제어 평면`         | 모델 행동과 실행 가능성을 통제하는 프롬프트/정책/설정/도구 설명의 결합.      |
| `ToolInvocation`    | 검증된 도구 호출을 실제 실행 단위로 표현하는 객체.                           |
| `ApprovalMode`      | PLAN, DEFAULT, AUTO_EDIT, YOLO처럼 실행 허용 수준을 바꾸는 모드.             |
| `PolicyEngine`      | 도구 호출과 명령 인자를 보고 ALLOW/ASK_USER/DENY 계열 결정을 내리는 엔진.    |
| `PromptProvider`    | 현재 런타임 상태를 읽어 시스템 프롬프트를 합성하는 provider.                 |
| `Context Processor` | 컨텍스트 graph/working buffer를 변환하는 압축, truncation, masking 단계.     |
| `Skill`             | 메타데이터는 항상 노출하고 본문은 필요할 때 불러오는 전문 지식 패키지.       |
| `Extension`         | skills, hooks, MCP, commands 등을 묶어 배포하는 확장 패키지.                 |
| `A2A`               | 원격 agent와 task/result를 주고받기 위한 agent-to-agent 프로토콜 계층.       |
