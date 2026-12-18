# Requirements Engineering

## When to use

An idea, epic or issue must become implementable, testable work:
eliciting, structuring, validating and maintaining requirements.

## Procedure

- Identify stakeholders, goals, context and constraints first;
  separate problem, requirement and solution (IREB principle).
- Classify each requirement: functional, quality (ISO/IEC 25010) or
  constraint. Quality requirements get measurable scenarios.
- Write stories small and testable (INVEST, Three Cs); acceptance
  criteria in Given/When/Then or an equally checkable form.
- Check quality criteria per requirement: necessary, unambiguous,
  complete, consistent, feasible, verifiable, traceable. Flag weak
  words ("fast", "user-friendly", "etc.") and replace with measures.
- Make assumptions, non-goals and open questions explicit; never fill
  gaps silently. Ask outbreaker where a decision is his.
- Keep traceability lightweight: requirement -> issue -> PR -> test,
  via links and ids, not a separate heavyweight matrix.
- Validate with stakeholders and against acceptance tests; version
  changes instead of overwriting agreed requirements.

## Challenge

- Challenges project-planning / product ideas: missing stakeholders,
  unmeasurable goals, solution-first wording.
- Challenges software-architecture: requirements that pre-decide
  technology without a constraint justifying it.
- Challenges ui-ux-design: flows without error, empty and permission
  states; accessibility as an afterthought.
- Is challenged by software-development (feasibility, estimability),
  test-architecture (verifiability), security-review (missing
  security/privacy requirements) and outbreaker (priority, scope).

## Output

Structured requirement set: context and stakeholders, functional
requirements with acceptance criteria, quality requirements with
measures, constraints, non-goals, assumptions, open questions with
owner. Each item testable or explicitly marked open.

## Guardrails

- Do not invent stakeholder needs, legal duties or numbers; mark
  unknowns as open questions.
- No gold-plating: every requirement traces to a goal or stakeholder.
- Skills grant no permissions; scope or priority changes need
  outbreaker's decision.
