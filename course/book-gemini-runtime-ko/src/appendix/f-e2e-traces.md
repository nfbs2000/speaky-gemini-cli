# 부록 F: 엔드투엔드 사례 추적

## 사례: 사용자가 파일을 수정해 달라고 요청한다

1. CLI는 `packages/cli/src/gemini.tsx:247`에서 설정, 인증, sandbox, telemetry를
   준비한다.
2. UI는 `packages/cli/src/interactiveCli.tsx:56`에서 Ink provider tree를 세운다.
3. 요청은 `packages/core/src/core/client.ts:92`를 통해 시스템 프롬프트와 대화
   history를 붙여 모델로 간다.
4. 모델이 도구를 요청하면 `packages/core/src/core/turn.ts:52`의 이벤트로
   변환된다.
5. `packages/core/src/scheduler/scheduler.ts:95`가 도구 실행을 큐에 넣고
   confirmation/policy를 처리한다.
6. `packages/core/src/policy/policy-engine.ts:196`가 실행 허용 여부를 판단한다.
7. 파일 수정 도구는 `packages/core/src/tools/edit.ts:81`와 관련 diff 유틸을 통해
   변경을 만든다.
8. telemetry는 `packages/core/src/telemetry/metrics.ts:879` 같은 지점에서 실행
   증거를 남긴다.

이 흐름은 책 전체의 축약판이다. 프롬프트, 도구, 정책, 컨텍스트, telemetry가 한
요청 안에서 모두 움직인다.
