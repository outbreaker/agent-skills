# Agent Skills

outbreaker's skill library for autonomous, agent-driven projects.
Bo (Muse) orchestrates; Gemini and free OpenRouter models review
independently; `coder-local` (Qwen3-Coder 30B on outbreaker's GEEKOM
IT15) works asynchronously, step by step.

## How skills are maintained

- One skill per folder under `skills/`, each with `SKILL.md`
  (instructions), `skill.yaml` (metadata) and optional `references/`
  and `evals/`.
- `registry.yaml` is the index. Projects pin a skill version; a skill
  update never silently changes a running project.
- Changes go through pull requests. Skills are instructions to
  agents, so they are reviewed like code. A skill never grants
  permissions; what an agent may do is defined by the project.
- No secrets in skills, issues or references. Ever.

## Layout

- `skills/` — the skills themselves
- `templates/skill/` — starting point for a new skill
- `templates/project/` — starting point for a new autonomous project
  (AGENTS.md, issue templates, labels)
- `docs/autonomous-project-setup.md` — how a project runs from
  planning to implementation with agents
