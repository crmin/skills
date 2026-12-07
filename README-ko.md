# Skills

[English](README.md) | [한국어](README-ko.md)

Codex에서 사용하는 스킬과 에이전트 모음입니다.

## 설치

Planner와 Reviewers는 스킬과 에이전트가 함께 필요합니다. [Planner 설치](planners/INSTALL.md)와 [Reviewers 설치](reviewers/INSTALL.md)에서 각 구성 요소의 설치 방법을 확인할 수 있습니다.

그 외 스킬은 `SKILL.md`를 `~/.agents/skills/<스킬 이름>/`에 복사합니다. 스킬 이름은 파일 상단의 `name` 필드에 있습니다.

## 스킬

| 스킬 | 동작 |
| --- | --- |
| [planner](planner/SKILL.md) | 명시적으로 요청받으면 구현 계획을 수립하고 독립 검토를 거칩니다. 사용자 승인 후 구현을 시작합니다. |
| [reviewers](reviewers/SKILL.md) | 로컬 변경 사항을 네 에이전트로 검토합니다. 교차 검토를 거친 제안과 명세 불일치를 보고합니다. |
| [pocketbase-collection-operations](pocketbase-collection-operations/SKILL.md) | PocketBase Web API로 컬렉션 스키마를 조회, 생성, 변경, 삭제합니다. |
| [pr-gemini-review-handler](pr-review-handler/SKILL.md) | GitHub PR에서 Gemini의 리뷰 의견을 평가합니다. 필요한 수정을 적용하고 리뷰 스레드에 처리 결과를 남깁니다. |
| [working-docs](working-docs/SKILL.md) | `docs/`에서 계획, 초안, 작업 기록을 관리하고 명세와 README를 최신 상태로 유지합니다. |

## 에이전트

| 에이전트 | 동작 |
| --- | --- |
| [planner](planner/AGENTS.toml) | 명시적으로 호출하면 요구사항과 저장소를 확인하고 실행 계획을 작성합니다. |
| [correctness_guardian](reviewers/agents/correctness_guardian.toml) | 버그와 오류 처리 문제를 찾아 정확성과 신뢰성을 검토합니다. |
| [simplicity_guardian](reviewers/agents/simplicity_guardian.toml) | 코드의 가독성, 구조, 유지보수성을 검토하고 불필요한 복잡성을 찾습니다. |
| [performance_guardian](reviewers/agents/performance_guardian.toml) | 실행 비용과 자원 사용량, 확장성 문제를 검토합니다. |
| [spec_alignment_guardian](reviewers/agents/spec_alignment_guardian.toml) | 구현과 명세가 어긋난 부분을 찾고 다른 리뷰 제안이 명세와 충돌하는지 확인합니다. |
