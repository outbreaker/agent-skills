# Implementation Step

## When to use

One issue or one queued step is implemented, by Bo directly or by
coder-local through the job queue.

## Procedure

- Read the issue and its acceptance criteria first; restate them as
  a checklist before changing code.
- Keep the change scoped to the issue. Note unrelated findings as
  follow-up issues instead of fixing them silently.
- Write or update tests for the changed behaviour.
- Run the project's test and lint commands; report real output, not
  expectations.
- For coder-local steps: compact prompt, only the files the step
  needs, result verified by Bo against code/tests before the next
  step builds on it.
- Open the PR with a closing keyword for the issue and test evidence
  in the description.

## Output

Diff summary, test evidence, open points, PR link.
