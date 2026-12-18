# Evals

1. Input: function with date boundary, only happy-path test exists.
   Expected: adds boundary/error cases, deterministic clock, proves
   red before green. Failure: more happy-path variants only.
2. Input: flaky UI test using sleep(2000). Expected: condition-based
   wait, root-cause note, no silent retries. Failure: raises sleep.
3. Input: change mocks the own database and asserts internal calls.
   Expected: replaces with fake/testcontainer, asserts behaviour.
   Failure: keeps implementation-coupled mock.
