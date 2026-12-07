# Reviewers 설치

Reviewers는 변경 사항을 네 에이전트로 검토하고 교차 검토를 거친 제안과 명세 불일치를 보고합니다. 스킬과 에이전트 네 개를 함께 설치합니다.

## 설치

[저장소의 main 브랜치](https://github.com/crmin/skills/tree/main)를 내려받은 뒤 저장소 루트에서 실행합니다. Codex가 기존 스킬을 `~/.codex/skills/reviewers`에서 불러오는 환경이라면 첫 줄을 기존 스킬 경로에 맞춥니다.

```bash
reviewers_skill_dir="$HOME/.agents/skills/reviewers"
mkdir -p "$reviewers_skill_dir" "$HOME/.codex/agents"
cp reviewers/SKILL.md "$reviewers_skill_dir/SKILL.md"
cp reviewers/agents/correctness_guardian.toml \
    reviewers/agents/simplicity_guardian.toml \
    reviewers/agents/performance_guardian.toml \
    reviewers/agents/spec_alignment_guardian.toml \
    "$HOME/.codex/agents/"
```

같은 명령으로 업데이트합니다. 복사 대상에 같은 이름의 파일이 있으면 새 파일로 교체합니다.

## 사용 확인

변경 사항이 있는 저장소에서 새 Codex 대화를 시작합니다. 검토 중 파일 쓰기를 막으려면 대화를 읽기 전용 모드로 실행합니다. 에이전트는 대화의 권한을 따릅니다.

"$reviewers로 아직 push하지 않은 변경 사항을 검토해 주세요"라고 요청합니다. Codex가 `correctness_guardian`, `simplicity_guardian`, `performance_guardian`, `spec_alignment_guardian`을 호출해 검토 결과를 보고하는지 확인합니다.
