# Test Architecture

## When to use

A project or feature needs a test strategy, or the existing suite is
slow, flaky or blind to the risks that matter.

## Procedure

- Map the relevant ISO/IEC 25010 quality characteristics (functional
  suitability, reliability, security, performance, usability,
  maintainability) to concrete test goals; skip the rest explicitly.
- Rank failure modes by risk (probability x impact). Allocate test
  effort by risk, not by code size.
- Choose a test shape per component (pyramid, trophy, honeycomb):
  push every check to the lowest level that can catch the bug.
- Keep E2E tests to a small set of golden paths and smoke flows;
  cover domain rules with unit and port-to-port/integration tests.
- Demand testability from the architecture: clear interfaces, low
  coupling, dependency injection, controllable time/randomness/IO.
- Define quality gates: which suites block a merge, runtime budgets
  per suite, flake budget, coverage/mutation signals (never a vanity
  percentage alone).
- Plan test data, environments and doubles strategy per level;
  prefer testcontainers/fakes over shared test systems.
- Budget test maintenance: refactor and delete tests like code.

## Challenge

- Challenges software-architecture: untestable seams, hidden state,
  missing observability. Challenges requirements-engineering:
  untestable acceptance criteria. Challenges test-development:
  wrong level, brittle or duplicated tests.
- Challenged by security-review (abuse cases in the risk matrix),
  devops-platform (suite runtime, CI cost) and ui-ux-design
  (accessibility and usability checks missing from the strategy).

## Output

Test strategy note: quality goals, risk matrix, test shape per
component, levels/tools, gates with budgets, open testability demands.

## Guardrails

- Never prescribe 100% coverage or a fixed pyramid ratio as dogma.
- Never accept a strategy whose feedback loop is slower than the
  team's change rate; state the runtime budget instead.
