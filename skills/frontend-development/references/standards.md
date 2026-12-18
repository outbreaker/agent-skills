# Standards — Frontend Development

Detail behind `SKILL.md`; load only when needed.

## Accessibility (WCAG 2.2 AA)

- Four principles: perceivable, operable, understandable, robust.
  AA is the usual legal/product target (incl. European Accessibility
  Act scope).
- Semantic HTML first; ARIA only to fill gaps, patterns per ARIA
  Authoring Practices Guide (tabs, dialogs, menus incl. keyboard
  interaction).
- Contrast: 4.5:1 normal text, 3:1 large text and UI components
  (1.4.3, 1.4.11). Target size minimum 24×24 CSS px (2.5.8).
  Visible focus (2.4.7), focus not obscured (2.4.11), labels and
  instructions on inputs (3.3.2), name/role/value exposed (4.1.2).
- Testing mix: automated scans (axe-core, Lighthouse) in CI plus
  manual keyboard and screen-reader passes; automation catches
  roughly a third of issues, so manual checks are mandatory.
- Alt text is contextual; AI-generated alt text must be reviewed,
  never shipped blind.

## Performance (Core Web Vitals)

- Good thresholds at the 75th percentile of real visits:
  LCP ≤ 2.5 s (loading), INP ≤ 200 ms (responsiveness, replaced FID
  in March 2024), CLS ≤ 0.1 (visual stability).
- Levers: prioritise critical content, code-splitting, defer
  non-critical JS, avoid long main-thread tasks (>50 ms), responsive
  images with `srcset`/`<picture>` in AVIF/WebP, lazy-load below
  the fold, reserve dimensions for media and embeds (CLS).
- Gate regressions in CI (Lighthouse budgets) and watch field data
  where available; lab scores alone are not proof.

## Components and state

- Components expose explicit props incl. accessibility props
  (accessible name, role where needed); design-system components
  carry an a11y checklist (contrast, states, keyboard flow).
- Local state by default; lift/globalise only for cross-cutting
  concerns; server state via the project's data-fetching layer with
  explicit loading/error/empty handling.

## Sources

Internet:

- WCAG 2.2 / Core Web Vitals thresholds summary:
  https://www.hilltechlabs.com/standards.html
- Core Web Vitals and WCAG reference values:
  https://agenciabait.com/en/thinking/performance-accessibility-conversion-corporate-website-priorities

Developer Intelligence MCP (entwickler.de), queried 2026-12-18:

- Fokus, Tastaturbedienung und Semantik (iJS Magazin):
  https://entwickler.de/reader/reading/ijs-magazin/6.2025/572fa05c7ac3734cef637a87
- Barrierefreiheit von Web Components (Java Magazin):
  https://entwickler.de/reader/reading/java-magazin/2.2022/e702c0a252a7b09253324f7b
- Farbkontrastverhältnis und WCAG (iJS Magazin):
  https://entwickler.de/reader/reading/ijs-magazin/3.2025/a9f65fe06c131c3190741136
- Automatisierte und manuelle Barrierefreiheitstests (BASTA!):
  https://entwickler.de/reader/player/basta-herbst-2026/bridging-accessibility-pitfalls
- Best Practices für barrierefreie Formulare (W-JAX):
  https://entwickler.de/reader/player/w-jax-2025/best-practices-barrierefreie-formulare
