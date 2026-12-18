# Autonomous project setup

Goal: a new project runs from planning to implementation with agents,
as autonomously as possible, in GitHub.

## Roles

- outbreaker: product owner. Approves the plan and production merges.
- Bo (Muse): orchestrator. Owns tools, GitHub writes, verification
  and the final report. Implements or delegates each issue.
- Gemini / free OpenRouter models: independent reviewers. Never the
  same agent that implemented a change.
- coder-local: asynchronous worker on outbreaker's hardware. Step by
  step through the job queue, one skill context per step, compact
  prompts, results verified before the next step builds on them.

## Project repository

- `AGENTS.md`: project rules, architecture, commands, definition of
  done, which skills apply per phase, pinned skill versions.
- `docs/plan.md`: living plan. `docs/adr/`: architecture decisions.
- Issues are the work units, labelled by phase
  (`phase:planung`, `phase:umsetzung`, `phase:review`), agent
  (`agent:bo`, `agent:coder-local`, `agent:review`) and autonomy
  (`autonomie:voll`, `autonomie:freigabe`).
- Issue templates require acceptance criteria. No criteria, no
  autonomous work.
- Branch protection on `main`, CI as a required gate, PR template
  with test evidence.

## Flow

1. Idea -> Bo drafts epic + issues with the project-planning skill.
2. Gemini/OpenRouter challenge the plan independently.
3. outbreaker approves the plan once.
4. Issues are worked autonomously: implementation (Bo or
   coder-local), independent review, CI + preview test as gates.
5. Merge: autonomous only where `autonomie:voll` and all gates are
   green; otherwise outbreaker merges.
6. Every autonomous run leaves a trail: issue comments with steps,
   results and links.

## Guardrails

- Secrets only via GitHub Secrets / vault, never in skills or issues.
- Skills never grant permissions.
- Verify claims against code, tests and primary sources; agreement
  between models is not proof.
