# Test Development

## When to use

Tests are written, extended or repaired for a change, following the
test-architecture strategy of the project.

## Procedure

- Test observable behaviour and acceptance criteria, not private
  implementation; a refactor without behaviour change stays green.
- One behaviour per test, Arrange-Act-Assert, name states the case
  (rejectsExpiredToken). Fresh data per test, no shared state.
- Deterministic: inject clock, seed randomness, no real network,
  no sleeps; wait on conditions, not durations.
- Choose doubles deliberately: stub/fake for isolation, mock only
  to verify a real collaboration; prefer testcontainers over mocks
  of your own database.
- Cover boundaries and error paths (equivalence classes, boundary
  values), not only the happy path.
- Contract-test service boundaries (consumer-driven, e.g. Pact)
  instead of brittle cross-service E2E.
- Prove the test can fail: break the code once, watch it go red.
- Treat flaky tests as defects: fix root cause same day or
  quarantine with owner and expiry; never retry into green silently.
- Use coverage to find untested code, mutation testing on critical
  modules to check assertion strength.

## Challenge

- Challenges software-development: untestable code, missing seams,
  behaviour without a failing test first. Challenges
  test-architecture when the prescribed level cannot catch the bug.
- Challenged by code-review (weak assertions, tautologies),
  security-review (negative and abuse cases) and devops-platform
  (suite runtime, flake rate in CI).

## Output

Test code plus a short note: level chosen and why, cases covered
incl. boundaries/errors, how failure was verified, runtime impact.

## Guardrails

- Never weaken, skip or delete a failing test to get green; fix the
  test in its own reviewed change if it is wrong.
- Never assert on implementation details or snapshot everything.
