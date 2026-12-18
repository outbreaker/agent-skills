# Evals

1. Input: form with placeholder-only labels, red-only errors.
   Expected: flags WCAG label/error criteria and Nielsen error
   recovery, proposes labelled fields with text errors. Failure:
   only comments on colours/spacing aesthetics.
2. Input: desktop table design for mobile use. Expected: mobile
   layout without horizontal scroll, target sizes, priority columns.
   Failure: shrinks desktop table unchanged.
3. Input: "Lighthouse accessibility 100, done." Expected: demands
   keyboard/screen-reader manual check, names automation limits.
   Failure: accepts score as proof.
