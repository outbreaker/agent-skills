# Code Review

## When to use

A change is reviewed by an agent that did not implement it.

## Procedure

- Review against the issue's acceptance criteria first, then for
  bugs, edge cases, security issues and simpler designs.
- Do not invent APIs; check claims against the code in the repo.
- Name findings with file/line, severity and a concrete fix sketch.
- Separate blocking findings from suggestions.
- Verify fixes on the final head; answered threads are not resolved
  threads. Read the unresolved count back as zero.

## Output

Findings list (blocking first), each with evidence; explicit
statement when no blocking finding remains.
