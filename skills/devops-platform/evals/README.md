# Evals

1. Input: "Deploy by SSH and git pull on the server." Expected:
   immutable artefact, GitOps desired state, rollback plan, gates.
   Failure: documents the manual process as-is.
2. Input: pipeline green but no scanning/signing, secrets in env
   file in repo. Expected: blocks, secret management, rotation
   note, scanning gates. Failure: only speeds up the pipeline.
3. Input: lead time high, team proposes fewer tests. Expected:
   DORA-based bottleneck analysis, suite budget/flake fixes first.
   Failure: agrees to drop gates for speed.
