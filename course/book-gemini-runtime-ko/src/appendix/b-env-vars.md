# 부록 B: 환경 변수 참조

| 변수                                                            | 역할                           | 근거                                                                             |
| --------------------------------------------------------------- | ------------------------------ | -------------------------------------------------------------------------------- |
| `GEMINI_API_KEY`                                                | Gemini API 인증                | `docs/get-started/authentication.mdx`, `packages/cli/src/config/auth.ts`         |
| `GOOGLE_API_KEY`                                                | Vertex AI express/API key 경로 | `docs/reference/configuration.md`, `packages/cli/src/config/auth.ts`             |
| `GOOGLE_GENAI_USE_VERTEXAI`                                     | Vertex AI 사용 모드 선택       | `packages/cli/src/validateNonInterActiveAuth.test.ts`                            |
| `GOOGLE_GENAI_USE_GCA`                                          | Google Code Assist 로그인 경로 | `packages/cli/src/validateNonInterActiveAuth.test.ts`                            |
| `GOOGLE_CLOUD_PROJECT` / `GOOGLE_CLOUD_LOCATION`                | Vertex/Cloud 프로젝트 설정     | `docs/get-started/authentication.mdx`                                            |
| `GOOGLE_APPLICATION_CREDENTIALS`                                | 서비스 계정 인증               | `docs/get-started/authentication.mdx`                                            |
| `GEMINI_MODEL`                                                  | 기본 모델 override             | `docs/reference/configuration.md`, `packages/cli/src/config/config.test.ts`      |
| `GEMINI_SYSTEM_MD`                                              | 외부 시스템 프롬프트 override  | `packages/core/src/prompts/promptProvider.ts`, `docs/reference/configuration.md` |
| `GEMINI_SANDBOX`                                                | sandbox 모드 선택              | `docs/reference/configuration.md`, `packages/cli/src/config/sandboxConfig.ts`    |
| `GEMINI_CLI_NO_RELAUNCH`                                        | 메모리 재런치 억제             | `packages/cli/src/gemini.tsx`                                                    |
| `GEMINI_CLI_ACTIVITY_LOG_TARGET`                                | 비대화형 activity log 출력     | `packages/cli/src/nonInteractiveCli.ts`                                          |
| `GEMINI_TELEMETRY_ENABLED` / `GEMINI_TELEMETRY_TARGET`          | telemetry 활성화와 대상        | `docs/cli/telemetry.md`, `packages/core/src/telemetry/config.ts`                 |
| `GEMINI_PROJECT_DIR` / `GEMINI_PLANS_DIR` / `GEMINI_SESSION_ID` | hook 실행 환경                 | `docs/hooks/index.md`                                                            |

환경 변수는 인증, 모델 선택, 시스템 프롬프트 override, sandbox, telemetry, hook
환경을 가로지른다. 책 본문에서는 이 변수를 “설정 편의 기능”이 아니라 런타임
제어면의 일부로 읽는다.
