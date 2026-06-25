# 부록 E: 버전 진화 로그

이 책은 저장소의 현재 상태를 기준으로 하지만, Gemini CLI는 preview/nightly
변화가 빠르다. 버전 진화는 아래 파일을 기준으로 추적한다.

| 파일                            | 역할                    |
| ------------------------------- | ----------------------- |
| `package.json:3`                | 현재 패키지 버전 기준점 |
| `docs/changelogs/latest.md:12`  | 최신 정식 변경 사항     |
| `docs/changelogs/preview.md:14` | preview/nightly 변화    |
| `docs/releases.md:1`            | 릴리스 운영 문서        |
| `docs/changelogs/index.md:1`    | changelog 색인          |

개정판을 만들 때는 본문 전체를 다시 쓰기보다 “코드 앵커가 이동했는가”, “문서가
약속한 의미가 바뀌었는가”, “테스트가 새 행동을 고정했는가” 세 가지를 먼저
확인한다.
