# Software Architecture

## When to use

A system or feature needs structure, boundaries, technology choices or
quality trade-offs decided or reviewed before implementation.

## Procedure

- Read requirements, constraints, existing ADRs and code first; name
  what is unknown instead of assuming it.
- State the top quality goals (ISO/IEC 25010) and rank them; every
  decision must trace to a goal or constraint.
- Sketch context and containers (C4 levels 1-2); go deeper only where
  risk or complexity demands it. Diagrams as code, next to the code.
- Present at least two options for consequential decisions, with
  trade-offs, cost of reversal and rejected alternatives.
- Record accepted decisions as short ADRs (context, decision,
  consequences, status) in the repo; supersede, never silently edit.
- Define fitness functions / CI checks for constraints that must hold
  (dependency rules, budgets, contract tests).
- Keep the arc42 outline as checklist; fill only sections that earn
  their maintenance cost.

## Challenge

- Challenges requirements-engineering: unranked quality goals, missing
  constraints, requirements that pre-decide the solution.
- Challenges software-development / backend / frontend: boundary
  violations, coupling, shortcuts that break an ADR.
- Challenges devops-platform: deployment and operability assumptions.
- Is challenged by security-review (trust boundaries, attack surface),
  test-architecture (testability), api-design (contract boundaries)
  and outbreaker (cost, scope, reversibility).

## Output

Decision-ready note: context, quality goals, options with trade-offs,
recommendation, ADR draft(s), risks and open questions. No final
verdict on irreversible choices without outbreaker's approval.

## Guardrails

- No architecture astronautics: prefer the simplest structure that
  meets the ranked goals; justify every new component/service.
- Do not invent existing structure; verify against repo and runtime.
- Skills grant no permissions; production-affecting decisions stop
  for approval per project rules.
