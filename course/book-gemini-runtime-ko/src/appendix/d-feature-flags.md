# 부록 D: 실험/기능 플래그와 설정 표면

| 표면               | 위치                                                          | 읽는 법                                                  |
| ------------------ | ------------------------------------------------------------- | -------------------------------------------------------- |
| 실험 이름          | `packages/core/src/code_assist/experiments/flagNames.ts:7`    | 기능 플래그 이름을 먼저 확인한다.                        |
| 실험 로딩          | `packages/core/src/code_assist/experiments/experiments.ts:13` | 서버/로컬 실험 값이 어떻게 읽히는지 본다.                |
| CLI feature toggle | `packages/cli/src/utils/featureToggleUtils.ts:14`             | CLI 조건부 기능이 어디서 켜지는지 본다.                  |
| settings schema    | `packages/cli/src/config/settingsSchema.ts:1481`              | 사용자가 직접 만질 수 있는 experimental 설정을 확인한다. |
| preview changelog  | `docs/changelogs/preview.md:5`                                | 실험 기능이 릴리스 노트로 어떻게 공개되는지 본다.        |

기능 플래그는 코드 검색만으로 해석하면 위험하다. schema, changelog, 테스트,
문서가 함께 움직이는지 확인해야 실험, preview, 기본값, 제거 단계를 구분할 수
있다.
