# Technical Documentation

## When to use

Documentation is created or reviewed: README, guides, API docs,
ADRs, runbooks, release notes.

## Procedure

- Classify every piece by Diataxis: tutorial (learn by doing),
  how-to (task recipe), reference (dry facts), explanation (why).
  Never mix types in one page.
- Docs as code: same repo and PR as the change, reviewed like code;
  behaviour change without doc change is incomplete.
- Write for a named audience and task; front-load the outcome,
  keep steps checkable, show expected output for commands.
- API reference from the contract (OpenAPI/AsyncAPI) as single
  source of truth; generate, lint and diff it in CI for breaking
  changes.
- Record decisions as short ADRs: context, decision, alternatives,
  consequences; supersede, never rewrite history.
- Generate what can drift: examples from tests, diagrams from code,
  changelogs from commits/releases.
- Test the docs: link check, spell/terminology lint, run every
  command/snippet or mark it untested.
- Use the product's UI terms verbatim; one term per concept.

## Challenge

- Challenges software-development and software-architecture:
  undocumented behaviour, decisions without ADR, breaking API
  changes without migration notes. Challenges ui-ux-design when
  labels and docs diverge.
- Challenged by test-development (examples that do not run),
  devops-platform (runbooks that do not match the platform) and
  requirements-engineering (docs promising unbuilt features).

## Output

Documentation change plus note: Diataxis type and audience, source
of truth, generated vs. hand-written parts, checks run (links,
snippets, contract lint).

## Guardrails

- Never document secrets, tokens, private hostnames or personal
  data; use placeholders and outbreaker as the public name.
- Never present planned behaviour as shipped; mark status clearly.
