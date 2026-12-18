# UI/UX Design

## When to use

A screen, flow or component is designed or reviewed before or after
implementation, desktop and mobile.

## Procedure

- Start from the user task and context, not the data model: one
  primary action per screen, visible system status after every step.
- Review against Nielsen's 10 heuristics (visibility, real-world
  language, user control/undo, consistency, error prevention,
  recognition over recall, flexibility, minimalism, error recovery,
  help). Name the heuristic per finding.
- Design to WCAG 2.2 AA: semantic HTML and native controls before
  ARIA, keyboard operability, visible focus not obscured, contrast
  4.5:1 text / 3:1 large, target size at least 24x24 CSS px,
  labels and error identification, no redundant entry.
- Specify all states: empty, loading, error, success, disabled,
  offline; specify focus order and announcements for dynamic UI.
- Reuse design-system components and tokens (contrast, spacing,
  motion incl. prefers-reduced-motion); propose new components only
  with states and accessibility notes.
- Check mobile separately: touch targets, no horizontal scroll for
  tables/forms, content priority at small widths.
- Validate: automated axe/Lighthouse in CI plus manual keyboard and
  screen-reader walkthrough; automation alone is not proof.

## Challenge

- Challenges frontend-development: inaccessible markup, missing
  states, inconsistent components. Challenges
  requirements-engineering: flows without error/empty cases or
  unclear user goals.
- Challenged by test-development (untestable flows, missing test
  hooks), security-review (dark patterns, auth UX) and
  technical-documentation (labels vs. documented terms).

## Output

Design/review note: findings by heuristic and WCAG criterion with
severity, state and focus specification, component/token reuse,
mobile behaviour, validation steps performed.

## Guardrails

- Never ship colour-only meaning, placeholder-as-label or
  click-only interactions.
- Never claim accessibility from an automated score alone.
