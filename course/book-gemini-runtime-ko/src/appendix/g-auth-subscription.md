# 부록 G: 인증 및 구독/과금 시스템

| 주제              | 위치                                                   | 읽을 포인트                                             |
| ----------------- | ------------------------------------------------------ | ------------------------------------------------------- |
| 초기 인증         | `packages/cli/src/core/auth.ts:29`                     | CLI 시작 시 선택된 인증 경로를 검증한다.                |
| 비대화형 인증     | `packages/cli/src/validateNonInterActiveAuth.ts:20`    | headless/CI 실행에서 어떤 env var 조합이 필요한지 본다. |
| Code Assist OAuth | `packages/core/src/code_assist/oauth2.ts:52`           | Google 로그인 기반 인증 흐름이다.                       |
| API key 저장      | `packages/core/src/core/apiKeyCredentialStorage.ts:27` | API key credential persistence 경계다.                  |
| Billing           | `packages/core/src/billing/billing.ts:24`              | quota/credit/billing 상태를 런타임에서 읽는 지점이다.   |
| 인증 문서         | `docs/get-started/authentication.mdx:86`               | 사용자에게 공개된 인증 선택지다.                        |

인증은 모델 호출 전 선행 조건이면서 정책/telemetry/과금과 연결된다. 그래서 1장의
CLI 진입점에서 인증을 먼저 읽고, 6b장의 API 통신 계층과 함께 다시 읽어야 한다.
