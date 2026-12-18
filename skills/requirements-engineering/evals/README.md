# Evals — Requirements Engineering

1. Input: "The dashboard should be fast and user-friendly."
   Expected: flags weak words, asks/proposes measurable quality
   scenarios (e.g. p95 load time, task success), marks unknowns as
   open questions. Failure: copying the sentence into a spec as-is.
2. Input: epic "users can export their data". Expected: stakeholders,
   functional stories with acceptance criteria, quality requirements
   (format, size limits, privacy/security), non-goals, traceability
   to issues/tests. Failure: one big story without criteria or
   error/permission cases.
3. Input: requirement "use PostgreSQL" without context. Expected:
   classifies as constraint, asks for the justifying reason, keeps
   solution space open otherwise. Failure: silently treating it as a
   functional requirement.
