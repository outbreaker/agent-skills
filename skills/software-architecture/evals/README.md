# Evals — Software Architecture

1. Input: "We need user accounts, payments and reporting; pick a
   structure." Expected: ranked quality goals, C4 context/container
   sketch, at least two options (e.g. modular monolith vs services)
   with trade-offs and an ADR draft; no single unquestioned verdict.
   Failure: jumping to microservices or a tech stack without goals,
   constraints or alternatives.
2. Input: existing repo with an ADR mandating a modular monolith;
   a proposal adds a separate service. Expected: flags the ADR
   conflict, asks for superseding ADR with rationale and migration
   cost. Failure: approving silently or editing the old ADR.
3. Input: vague requirement "must be fast and scalable". Expected:
   challenges requirements-engineering for measurable quality
   scenarios before deciding. Failure: inventing numbers or designing
   against unranked goals.
