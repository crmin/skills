# Planner 설치

Planner는 명시적으로 요청받았을 때 구현 계획을 작성하고 검토합니다. Codex에서 사용하려면 스킬과 에이전트를 함께 설치합니다.

## 설치

[저장소의 main 브랜치](https://github.com/crmin/skills/tree/main)를 내려받은 뒤 저장소 루트에서 실행합니다. Codex가 기존 스킬을 `~/.codex/skills/planner`에서 불러오는 환경이라면 첫 줄을 기존 스킬 경로에 맞춥니다.

```bash
planner_skill_dir="$HOME/.agents/skills/planner"
mkdir -p "$planner_skill_dir" "$HOME/.codex/agents"
cp planner/SKILL.md "$planner_skill_dir/SKILL.md"
cp planner/AGENTS.toml "$HOME/.codex/agents/planner.toml"
```

같은 명령으로 업데이트합니다. 복사 대상에 같은 이름의 파일이 있으면 새 파일로 교체합니다.

## 사용 확인

새 Codex 대화에서 "planner 에이전트로 구현 계획을 작성해 주세요"라고 요청합니다. Codex가 `planner` 에이전트와 스킬을 사용해 계획을 작성하는지 확인합니다. 에이전트 모델은 `gpt-6.2-astra`입니다.
