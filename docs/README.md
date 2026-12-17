# 문서 안내

문서는 작성 시점이 아니라 **답하는 질문**에 따라 폴더를 나눈다. 찾는 내용의 질문을 먼저 고르면 폴더가 정해지고, 파일 이름이 주제를 나타낸다. 작성 규칙은 [문서 관리 정책](documentation-policy.md)에 있다.

## 폴더

| 폴더 | 답하는 질문 | 시작 문서 |
| --- | --- | --- |
| [`spec/`](spec/README.md) | 무엇을 보장하는가? |  |
| [`architecture/`](architecture/README.md) | 시스템은 어떻게 구성되는가? | [전체 구조](architecture/system-overview.md) |
| [`design/`](design/README.md) | 각 기능은 내부에서 어떻게 구현되는가? | [설계 목록](design/README.md) |
| [`rfcs/`](rfcs/README.md) | 무엇을 바꾸자고 제안했는가? | [RFC 목록](rfcs/README.md) |
| [`adr/`](adr/README.md) | 왜 그렇게 결정했는가? | [결정 목록](adr/README.md) |
| `docs/` | 무엇을 언제 개발하는가? | [개발 계획서](development-plan.md), [마일스톤](milestone.md), [개발 일정](schedule.md) |
| [`guides/`](guides/README.md) | 어떻게 사용하고 기여하는가? | [설치](guides/installation.md), [튜토리얼](guides/tutorials/README.md) |
| [`reference/`](reference/README.md) | 명령, 진단, 타깃의 정확한 정보는? | [CLI](reference/cli.md), [진단 코드](reference/diagnostics.md) |
| [`quality/`](quality/README.md) | 무엇을 만족해야 완성인가? | [릴리스 기준](quality/release-criteria.md) |
| [`reports/`](reports/README.md) | 실제로 무엇을 검증하고 측정했는가? |  |
| [`/examples/`](../examples/README.md) | 실행할 수 있는 예제는? | [예제 목록](../examples/README.md) |
| [`templates/`](templates/README.md) | 새 문서는 어떤 형식으로 쓰는가? | [설계 문서 템플릿](templates/design.md) |
| [`archive/`](archive/README.md) | 과거에는 어떻게 진행했는가? | [보관 문서 목록](archive/README.md) |

루트의 [비전](vision.md)은 프로젝트가 추구하는 목표와 원칙을 설명한다.

## 목적별 읽는 순서

| 목적 | 순서 |
| --- | --- |
| 처음 사용한다 | [설치](guides/installation.md) → [튜토리얼](guides/tutorials/README.md) |
| 코드를 수정한다 | [개발 환경](guides/contributing/development-setup.md) → 해당 [설계 문서](design/README.md) → [테스트 전략](quality/testing-strategy.md) |
| 남은 작업을 고른다 | [마일스톤](milestone.md) → [개발 일정](schedule.md) |
