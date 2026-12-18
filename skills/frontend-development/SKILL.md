# Frontend Development

## When to use

Building or changing browser UI: pages, components, forms, client
state. Visual/UX decisions themselves belong to ui-ux-design.

## Procedure

- Start from semantic HTML (`button`, `nav`, `label`, headings in
  order); add ARIA only where native elements cannot express the
  pattern, following the ARIA Authoring Practices.
- Meet WCAG 2.2 AA: keyboard operability with visible focus, focus
  trap and focus return in dialogs, contrast 4.5:1 text / 3:1 large
  text and UI components, target size at least 24×24 CSS px,
  meaningful alt text, no information by colour alone.
- Keep state as local as possible; global state only for genuinely
  shared concerns; derive instead of duplicating state.
- Handle loading, empty, error and offline states explicitly for
  every data view; never leave a spinner without a failure path.
- Respect performance budgets: Core Web Vitals at the 75th
  percentile — LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1. Code-split
  routes, defer non-critical JS, responsive images (`srcset`,
  modern formats), reserve space to avoid layout shift.
- Verify on the real preview, desktop and mobile viewport, all
  affected areas — not only the changed component. Run automated
  a11y checks (axe) plus a manual keyboard pass; automation finds
  only part of the issues.
- Test behaviour, not implementation: component tests by role/label,
  e2e for critical flows.

## Challenge

- Challenges ui-ux-design when a design breaks keyboard flow,
  contrast or target-size rules, and backend-development when an API
  shape forces N+1 client requests or exposes excess data.
- Is challenged by ui-ux-design (usability, consistency),
  security-review (XSS sinks, token storage, CSP) and
  test-architecture (a11y and e2e coverage).
- Settles disputes with measurements: axe report, Lighthouse/Web
  Vitals numbers, keyboard walkthrough — not screenshots alone.

## Output

Diff plus: preview verification (desktop + mobile, areas checked),
a11y check results, Web Vitals impact if measurable, and states
covered (loading/empty/error).

## Guardrails

- No `div`-buttons, no removed focus outlines, no placeholder-as-
  label; never ship a keyboard trap.
- No unsanitised HTML injection (`innerHTML` and equivalents) with
  user data; no secrets or tokens in client code or storage beyond
  the project's approved auth pattern.
- Do not add a dependency for what the platform or existing stack
  already does; justify bundle-size cost.
- Stop and escalate when a design cannot meet WCAG AA without a
  product decision.
