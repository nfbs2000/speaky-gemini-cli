# 부록 H: 프롬프트 파일 인덱스

| 파일                                                                  | 역할                                       |
| --------------------------------------------------------------------- | ------------------------------------------ |
| `packages/core/src/prompts/promptProvider.ts`                         | 동적 시스템 프롬프트 provider              |
| `packages/core/src/prompts/snippets.ts`                               | 정적 prompt snippets                       |
| `packages/core/src/prompts/snippets.legacy.ts`                        | legacy snippets 비교점                     |
| `packages/core/src/core/prompts.ts`                                   | core prompt 공개 함수와 compression prompt |
| `packages/core/src/prompts/mcp-prompts.ts`                            | MCP prompt surface                         |
| `packages/core/src/prompts/prompt-registry.ts`                        | prompt registry                            |
| `packages/core/src/routing/strategies/classifierStrategy.ts`          | 모델 라우팅 분류기 prompt                  |
| `packages/core/src/routing/strategies/numericalClassifierStrategy.ts` | 숫자 complexity classifier prompt          |
| `packages/core/src/agents/codebase-investigator.ts`                   | 내장 codebase investigator agent prompt    |
| `packages/core/src/agents/skill-extraction-agent.ts`                  | skill extraction agent prompt              |

프롬프트를 읽을 때는 정적 지침, 동적 상태 주입, classifier prompt,
agent-specific prompt를 구분한다. 이 네 종류를 섞어 읽으면 “모델에게 항상
주어지는 지침”과 “특정 도구/agent/분류 작업에서만 쓰이는 지침”이 혼동된다.
