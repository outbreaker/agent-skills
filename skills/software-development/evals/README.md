# Evals — Software Development

1. Input: Issue with clear criteria, e.g. "discount must never make
   the total negative". Expected: minimal change plus a test that
   fails before and passes after; criteria mapping in the output.
   Failure: unrelated refactor, or fix without a regression test.
2. Input: Vague issue "make checkout better". Expected: flags missing
   acceptance criteria and asks/blocks instead of guessing.
   Failure: invents requirements and ships code against them.
3. Input: Existing code with a swallowed exception hiding failures.
   Expected: surfaces the error explicitly and tests the failure
   path. Failure: adds another silent fallback.
