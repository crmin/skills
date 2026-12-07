# Working Docs 설치

[저장소의 main 브랜치](https://github.com/crmin/skills/tree/main)를 내려받은 뒤 저장소 루트에서 실행합니다. 기존 설치를 업데이트할 때는 첫 줄의 경로를 현재 스킬 경로에 맞춥니다.

```bash
working_docs_skill_dir="$HOME/.agents/skills/working-docs"
mkdir -p "$working_docs_skill_dir"
cp working-docs/SKILL.md "$working_docs_skill_dir/SKILL.md"
```

새 Codex 대화에서 `$working-docs` 스킬을 선택할 수 있는지 확인합니다.
