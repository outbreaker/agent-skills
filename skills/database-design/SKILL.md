# Database Design

## When to use

Designing or changing schemas, queries, indexes, transactions and
migrations, in relational or document stores.

## Procedure

- Model from access patterns and invariants: normalise to 3NF by
  default; denormalise only after measuring, and document the
  consistency mechanism that keeps copies correct.
- Enforce invariants in the database (PK, FK, UNIQUE, CHECK,
  NOT NULL), not only in application code.
- Index for real queries: filter/sort/join columns, composite index
  column order by selectivity and query shape; weigh read gain
  against write cost; verify with EXPLAIN on realistic data volume.
- Keep transactions short; never hold one open across external calls.
  Choose isolation deliberately; prevent lost updates with atomic
  conditional updates, row locks or optimistic version checks; make
  serialization/deadlock retries idempotent.
- Prevent N+1: count executed statements per request in tests/logs;
  batch, join or eager-load deliberately instead of lazy loops.
- Migrate expand-and-contract: add nullable/new shape old code
  ignores → dual-write → batched backfill → verify parity → switch
  reads → contract in a later release. Versioned migration scripts,
  reviewed like code; set lock/statement timeouts so DDL fails fast
  instead of queueing traffic.
- Plan data lifecycle: retention, archival, backup/restore test,
  and what happens on delete (cascade vs. restrict vs. soft delete).

## Challenge

- Challenges backend-development on access patterns that need
  unbounded scans, N+1 loops or long transactions, and
  requirements-engineering when retention/deletion rules are
  undefined.
- Is challenged by security-review (tenant isolation, PII storage,
  injection), software-architecture (data ownership between
  services) and test-architecture (migration and concurrency tests).
- Settles disputes with EXPLAIN plans, row-count/lock measurements
  and migration rehearsal on a production-like copy.

## Output

Schema/migration diff with: invariant list, index rationale with
EXPLAIN evidence, transaction/isolation decisions, expand-contract
step plan incl. rollback point, and backfill verification query.

## Guardrails

- No ORM auto-DDL in production; no destructive migration (drop/
  rename) in the same deploy that stops using the old shape.
- No migration without a rehearsed rollback or restore path for
  irreversible steps; those need explicit approval.
- No plaintext secrets or unnecessary PII; encrypt/hash per the
  project's security standard, minimise stored personal data.
- Stop and escalate when a change needs downtime, data loss risk or
  a cross-service data-ownership decision.
