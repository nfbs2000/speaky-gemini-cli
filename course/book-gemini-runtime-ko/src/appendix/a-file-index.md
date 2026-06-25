# 부록 A: 주요 파일 인덱스

| 경로                                                                 | 연결 장           | 왜 먼저 읽어야 하는가                                                           |
| -------------------------------------------------------------------- | ----------------- | ------------------------------------------------------------------------------- |
| `packages/cli/src/gemini.tsx`                                        | 1장, 24장         | 프로세스, 세션, 인증, sandbox, telemetry, UI 진입을 한곳에서 묶는 CLI 운영 경계 |
| `packages/cli/src/interactiveCli.tsx`                                | 1장               | Ink UI와 터미널 적응 계층                                                       |
| `packages/core/src/config/config.ts`                                 | 1장, 24장         | 정책, 도구, 스킬, 훅, 에이전트, 메모리를 보관하는 조립 루트                     |
| `packages/core/src/core/client.ts`                                   | 1장, 3장, 9장     | 대화 엔진, 프롬프트, 압축, 모델 호출의 중심                                     |
| `packages/core/src/core/turn.ts`                                     | 3장, 9장, 26장    | 이벤트 타입과 턴 상태 기계                                                      |
| `packages/core/src/scheduler/scheduler.ts`                           | 3장, 4장, 24장    | 도구 실행 큐와 confirmation 상태 관리                                           |
| `packages/core/src/tools/tools.ts`                                   | 2장, 6장, 8장     | 도구 계약, invocation, confirmation, kind 분류                                  |
| `packages/core/src/tools/tool-registry.ts`                           | 2장               | 정적/MCP/discovered 도구 등록                                                   |
| `packages/core/src/prompts/promptProvider.ts`                        | 5장, 8c, 8d, 15장 | 동적 시스템 프롬프트 합성                                                       |
| `packages/core/src/policy/policy-engine.ts`                          | 16장, 17장        | 권한 결정과 실행 전 정책 판정                                                   |
| `packages/core/src/context/chatCompressionService.ts`                | 9장               | 자동 압축 split과 요약 실행                                                     |
| `packages/core/src/context/toolOutputMaskingService.ts`              | 10장              | 큰 도구 출력 외부화와 마스킹                                                    |
| `packages/core/src/hooks/hookSystem.ts`                              | 18장              | hook lifecycle 실행                                                             |
| `packages/core/src/skills/skillManager.ts`                           | 22장              | skill discovery와 활성 상태 관리                                                |
| `packages/core/src/agents/agentLoader.ts`                            | 20장              | agent markdown을 실행 정의로 변환                                               |
| `packages/core/src/routing/modelRouterService.ts`                    | 7장, 21장         | 모델 라우팅 전략 실행                                                           |
| `packages/cli/src/config/extension-manager.ts`                       | 22b장             | extension 설치, hydration, enablement                                           |
| `packages_dart/gemini_agent_core/lib/src/agent/harness_session.dart` | 29장              | Gemini CLI 패턴의 Dart 하니스 포트                                              |

## 재독 경로

1. `packages/core/src/config/config.ts`
2. `packages/core/src/core/client.ts`
3. `packages/core/src/prompts/promptProvider.ts`
4. `packages/core/src/policy/policy-engine.ts`
5. `packages/core/src/scheduler/scheduler.ts`
6. `packages/core/src/context/chatCompressionService.ts`
7. `packages/core/src/agents/registry.ts`
