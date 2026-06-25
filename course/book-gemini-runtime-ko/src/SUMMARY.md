# 목차

[서문](./preface.md)

---

# 제1부: 아키텍처 — Gemini CLI는 어떻게 작동하는가

- [1장: AI 코딩 에이전트의 전체 기술 스택](./part1/ch01.md)
- [2장: 도구 시스템 — 모델의 손이 되는 도구 계약](./part1/ch02.md)
- [3장: 에이전트 루프 — 사용자 입력에서 모델 응답까지](./part1/ch03.md)
- [4장: 도구 실행 오케스트레이션 — 권한, 동시성, 스트리밍, 인터럽트](./part1/ch04.md)
- [4b장: 플랜 모드 — 뛰기 전에 살펴보기](./part1/ch04b.md)

---

# 제2부: 프롬프트 엔지니어링 — 제어 평면으로서의 시스템 프롬프트

- [5장: 시스템 프롬프트 아키텍처](./part2/ch05.md)
- [6장: 프롬프트를 통한 동작 제어](./part2/ch06.md)
- [6b장: API 통신 계층 — 재시도, 스트리밍, 성능 저하 대응](./part2/ch06b.md)
- [7장: 모델별 튜닝과 라우팅 전략](./part2/ch07.md)
- [8장: 마이크로 하니스로서의 도구 프롬프트](./part2/ch08.md)
- [8c장: 정적 시스템 프롬프트 — 기본 성격과 작업 규칙](./part2/ch08c.md)
- [8d장: 동적 프롬프트 레이어 — 세션, 메모리, 스킬, MCP가 뒤에 붙는 법](./part2/ch08d.md)
- [8e장: 도구 설명 프롬프트 — Shell, Read, Grep, Agent는 어떻게 행동을 유도하나](./part2/ch08e.md)
- [8f장: 권한/분류기 프롬프트 — 자동 승인과 deny 규칙의 숨은 제어 평면](./part2/ch08f.md)

---

# 제3부: 컨텍스트 관리 — 1M 토큰 아레나

- [9장: 자동 컴팩션 — 언제, 어떻게 컨텍스트가 압축되는가](./part3/ch09.md)
- [10장: 컴팩션 이후의 파일 상태 보존](./part3/ch10.md)
- [11장: 마이크로 컴팩션 — 정밀한 컨텍스트 가지치기](./part3/ch11.md)
- [12장: 토큰 예산 전략](./part3/ch12.md)

---

# 제4부: 프롬프트 캐싱 — 숨겨진 비용 최적화기

- [13장: 프롬프트 캐싱 — 숨겨진 비용 최적화기](./part4/ch13.md)
- [14장: 캐시 브레이크 감지 시스템](./part4/ch14.md)
- [15장: 캐시 최적화 패턴](./part4/ch15.md)

---

# 제5부: 안전성과 권한 — 심층 방어

- [16장: 권한 시스템](./part5/ch16.md)
- [17장: YOLO와 자동 승인 — 빠른 실행의 비용](./part5/ch17.md)
- [17b장: 프롬프트 인젝션 방어 — 입력 정제에서 심층 방어까지](./part5/ch17b.md)
- [18장: 훅 — 사용자 정의 가로채기 지점](./part5/ch18.md)
- [18b장: 샌드박스 시스템 — Seatbelt에서 Bubblewrap까지](./part5/ch18b.md)
- [19장: GEMINI.md — 오버라이드 계층으로서의 사용자 지침](./part5/ch19.md)

---

# 제6부: 고급 서브시스템

- [20장: 에이전트 생성과 오케스트레이션](./part6/ch20.md)
- [20b장: 팀과 멀티프로세스 협업](./part6/ch20b.md)
- [20c장: 원격 멀티 에이전트 계획 수립](./part6/ch20c.md)
- [21장: Effort, Fast Mode, Thinking](./part6/ch21.md)
- [22장: Skills 시스템 — 기본 제공에서 사용자 정의까지](./part6/ch22.md)
- [22b장: Extensions 시스템 — 패키징에서 마켓플레이스 확장까지](./part6/ch22b.md)
- [23장: 기능 플래그와 실험 파이프라인](./part6/ch23.md)
- [23b장: 기능 플래그의 생명주기 — 실험에서 기본값까지](./part6/ch23b.md)
- [24장: 세션 간 메모리 — 망각에서 지속적 학습으로](./part6/ch24.md)

---

# 제7부: AI 에이전트 구축자를 위한 교훈

- [24장: 하니스 엔지니어링 원칙](./part7/ch24.md)
- [25장: 구축자 관점의 컨텍스트 관리](./part7/ch25.md)
- [26장: 프로덕션급 AI 코딩 패턴](./part7/ch26.md)
- [27장: Gemini CLI의 한계](./part7/ch27.md)
- [28장: 옵저버빌리티 엔지니어링 — logEvent에서 프로덕션급 텔레메트리까지](./part7/ch28.md)
- [29장: Dart 런타임 포트로 보는 구축자 실험](./part7/ch29.md)
- [30장: 나만의 AI 에이전트 만들기 — Gemini CLI 패턴에서 실전까지](./part7/ch30.md)

---

# 제8부: Desktop Electron Runtime — SDK/Core 실행과 모니터링

- [31장: Electron 실행 경로 — Renderer에서 GeminiProcess까지](./part8/ch31.md)
- [31b장: SDK/Core 조립 — Config, Scheduler, LegacyAgentSession](./part8/ch31b.md)
- [31c장: Runtime Event 시각화 — stream, archive, history](./part8/ch31c.md)
- [31d장: Desktop Monitoring Try — 실행 경로를 직접 추적하기](./part8/ch31d.md)

---

# 제9부: Course Evidence — OTel 밖의 core 결정을 증거로 만들기

- [32장: Course Evidence 문제 정의 — OTel 밖의 core branch](./part9/ch32.md)
- [32b장: Core Instrumentation — courseEvidence() helper와 call site](./part9/ch32b.md)
- [32c장: Projection Pipeline — JSONL에서 OTel과 Trajectory까지](./part9/ch32c.md)
- [32d장: Course Evidence 시각화와 운영 기준](./part9/ch32d.md)

---

# 부록

- [부록 A: 주요 파일 인덱스](./appendix/a-file-index.md)
- [부록 B: 환경 변수 참조](./appendix/b-env-vars.md)
- [부록 C: 용어집](./appendix/c-glossary.md)
- [부록 D: 실험/기능 플래그와 설정 표면](./appendix/d-feature-flags.md)
- [부록 E: 버전 진화 로그](./appendix/e-version-evolution.md)
- [부록 F: 엔드투엔드 사례 추적](./appendix/f-e2e-traces.md)
- [부록 G: 인증 및 구독/과금 시스템](./appendix/g-auth-subscription.md)
- [부록 H: 프롬프트 파일 인덱스](./appendix/h-prompt-file-index.md)
