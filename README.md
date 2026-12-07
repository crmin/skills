# Skills

[English](README.md) | [한국어](README-ko.md)

A collection of skills and agents for Codex.

## Install

Planner and Reviewers each require a skill and custom agents. Follow the [Planner installation guide](planners/INSTALL.md) or the [Reviewers installation guide](reviewers/INSTALL.md) to install the components.

For the other skills, copy `SKILL.md` to `~/.agents/skills/<skill-name>/`. Use the `name` field at the top of the file as the skill name.

## Skills

| Skill | What it does |
| --- | --- |
| [planner](planner/SKILL.md) | Creates an implementation plan on request and has it independently reviewed. Implementation starts after user approval. |
| [reviewers](reviewers/SKILL.md) | Reviews local changes with four agents. Reports proposals that pass peer review and flags discrepancies between the implementation and specifications. |
| [pocketbase-collection-operations](pocketbase-collection-operations/SKILL.md) | Reads, creates, updates, and deletes PocketBase collection schemas through the Web API. |
| [pr-gemini-review-handler](pr-review-handler/SKILL.md) | Evaluates Gemini review comments on a GitHub pull request, applies warranted changes, and records the outcome in the review threads. |
| [working-docs](working-docs/SKILL.md) | Manages plans, drafts, and work notes in `docs/` and keeps specifications and READMEs up to date. |

## Agents

| Agent | What it does |
| --- | --- |
| [planner](planner/AGENTS.toml) | Reads the requirements and inspects the repository to create an implementation plan when explicitly invoked. |
| [correctness_guardian](reviewers/agents/correctness_guardian.toml) | Reviews correctness and reliability by looking for bugs and error-handling problems. |
| [simplicity_guardian](reviewers/agents/simplicity_guardian.toml) | Reviews readability, structure, and maintainability, and looks for unnecessary complexity. |
| [performance_guardian](reviewers/agents/performance_guardian.toml) | Reviews execution cost, resource use, and scalability. |
| [spec_alignment_guardian](reviewers/agents/spec_alignment_guardian.toml) | Finds discrepancies between the implementation and specifications and checks other review proposals for conflicts with the specifications. |
