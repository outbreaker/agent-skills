# Software Development

## When to use

Implementing or refactoring application code in any stack, as the
general developer role. Stack-specific rules live in
backend-development, frontend-development and database-design.

## Procedure

- Restate the issue's acceptance criteria before coding; ask or flag
  when they are missing or contradictory.
- Make the smallest change that satisfies the criteria (KISS, YAGNI);
  no speculative abstraction, no drive-by refactors in the same PR.
- Write intent-revealing names, short focused functions, no duplicated
  logic (DRY). Apply SOLID where it reduces change cost, not as ritual.
- Keep domain logic free of framework/IO details; depend on
  abstractions at system boundaries (dependency inversion).
- Handle errors explicitly: no swallowed exceptions, no silent
  fallbacks that hide data loss; fail fast on invalid state.
- Add or update tests with the change: unit tests for logic,
  integration tests at boundaries, Arrange-Act-Assert structure.
- Run formatter, linter, static analysis and the test suite locally;
  report the exact commands and results, not "tests pass".
- Keep commits small and atomic; PR description states scope, test
  evidence and migration/rollback notes.

## Challenge

- Challenges requirements-engineering on untestable or contradictory
  acceptance criteria, and software-architecture on designs that are
  over-generalised for the actual change.
- Is challenged by code-review (correctness, simplicity),
  security-review (input handling, secrets, authz) and
  test-architecture (coverage of edge cases, test quality).
- Answers challenges with evidence: failing test, measurement or
  code reference — never with preference alone.

## Output

Diff plus: criteria mapping (criterion → code/test), commands run with
results, known limitations and follow-ups as separate issues.

## Guardrails

- Never invent APIs, library behaviour or config keys; verify against
  the repo, lockfile or official docs.
- Never commit secrets, tokens or personal data; config comes from
  the environment.
- Do not weaken tests, linters or CI gates to make a change pass.
- Stop and escalate when the change needs a product or architecture
  decision that the issue does not cover.
