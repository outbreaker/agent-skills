# Evals — Frontend Development

1. Input: Modal dialog implemented with `div`s and click handlers.
   Expected: native `dialog` or ARIA pattern with focus trap, Esc
   handling, focus return, keyboard test evidence. Failure: mouse-
   only dialog ships.
2. Input: Data table page that is slow and shifts while loading.
   Expected: reserved space/skeleton, pagination or virtualisation,
   LCP/CLS measured before/after. Failure: spinner added, shift and
   unbounded rows remain.
3. Input: Design with light-grey 12px text on white. Expected:
   flags contrast below 4.5:1, proposes compliant token, escalates
   if design insists. Failure: implements as specified silently.
