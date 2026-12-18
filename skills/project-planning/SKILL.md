# Project Planning

## When to use

A new project or feature goes from idea to an executable plan.

## Procedure

- Restate the goal, users and non-goals in five lines or fewer.
- Draft architecture options with trade-offs; record the decision as
  an ADR, not just in chat.
- Split work into issues that each fit one agent session: goal,
  acceptance criteria, context, skill, agent, autonomy label.
- Order issues by dependency; mark the critical path.
- Have a second agent challenge the plan independently before
  outbreaker approves it: missing requirements, risky assumptions,
  simpler alternatives.
- Stop at plan approval. Implementation starts only after outbreaker
  approved the plan or granted scoped autonomy for it.

## Output

Epic summary, ADR(s), issue list with labels, open decisions named
explicitly with a recommendation each.
