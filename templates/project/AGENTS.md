# Project rules for agents

## Project

<What this is, for whom, current phase.>

## Architecture

<Stack, key components, links to docs/adr/.>

## Commands

- Build: `<command>`
- Test: `<command>`
- Lint: `<command>`

## Skills (pinned)

- project-planning 0.1.0
- implementation-step 0.1.0
- code-review 0.1.0

## Definition of done

- Acceptance criteria of the issue met and evidenced.
- CI green, preview tested where applicable.
- Independent review done; findings resolved, not just answered.
- PR links the issue with a closing keyword.

## Autonomy

- `autonomie:voll`: agents may merge when all gates are green.
- `autonomie:freigabe`: stop before merge; outbreaker decides.
- Production deploys always need outbreaker unless stated here.
