# Standards — Database Design

Detail behind `SKILL.md`; load only when needed.

## Modelling

- Normalise to 3NF to avoid update anomalies; stop before
  over-normalisation hurts measured query performance.
- Denormalisation is a measured optimisation: document which joins
  it removes and how copies stay consistent (dual-write, triggers,
  derived-data rebuild).
- Constraints are the last line of defence: foreign keys, unique and
  check constraints, NOT NULL where the domain requires a value.
- Even schema-less stores need an evolution strategy: version
  attributes, lazy migration or background backfill.

## Indexes and queries

- Index columns used in filters, joins and sorts; composite index
  order follows query shape (equality columns first, then range/
  sort). Every index taxes writes — remove unused ones.
- Verify with EXPLAIN/EXPLAIN ANALYZE on production-like volume;
  watch slow-query logs and per-request statement counts.
- N+1: detect by counting statements, fix with joins, batch fetch
  or deliberate eager loading; guard with a query-count test.

## Transactions and concurrency

- ACID where invariants demand it; pick isolation per use case —
  higher isolation trades throughput and can still abort, so retries
  must be idempotent (e.g. SQLSTATE 40001/40P01 in PostgreSQL).
- Lost-update defences: atomic conditional UPDATE, SELECT … FOR
  UPDATE, or optimistic locking with a version column.
- Short transactions, deterministic lock ordering, no external I/O
  while holding locks; watch idle-in-transaction sessions.

## Migrations without downtime (expand-and-contract)

1. Expand: add new column/table/index in a form old code ignores
   (nullable, non-volatile default, concurrent index build).
2. Dual-write both shapes; reads still on the old shape.
3. Backfill in small committed batches, resumable by key.
4. Verify parity (counts, checksums on key columns).
5. Switch reads; keep dual-write for one release (rollback window).
6. Contract: drop the old shape in a separate, later deploy —
   irreversible without backup, needs explicit approval.
- Set short lock_timeout/statement_timeout on migration sessions so
  DDL fails fast instead of blocking traffic behind a pending
  exclusive lock. Versioned tools (Flyway/Liquibase or framework
  migrations) in CI/CD; never ORM auto-DDL in production.

## Sources

Internet:

- Expand/contract migration order and lock behaviour:
  https://octomind.run/tap/skills/database-design-and-migrations
- Transactions, isolation, lost updates, migrations:
  https://courses.quarry.space/courses/backend-development/databases-transactions-and-caching/transactions-isolation-migrations/

Developer Intelligence MCP (entwickler.de), queried 2026-12-18:

- Normalisierung und Datenredundanz (PHP Magazin):
  https://entwickler.de/reader/reading/php-magazin/5.2019/bc8b2fd18c4e0f20ba0b985d
- Datenbank-Concurrency aus Architektursicht (JAX):
  https://entwickler.de/reader/player/jax-2026/concurrency-aus-architektursicht
- Automatisiertes Datenbank-Deployment im DevOps-Prozess (BASTA!):
  https://entwickler.de/reader/player/basta-herbst-2022-002/automatisiertes-datenbank-deployment-im-devops-prozess
- Schrittweiser Datenbankschemaumbau (Java Magazin):
  https://entwickler.de/reader/reading/java-magazin/11.2015/0c8d1e34640c415a43a13603
- Datenbankdesign: Performance, Wartbarkeit, Stabilität (BASTA!):
  https://entwickler.de/reader/player/basta-herbst-2026/datenbankdesign-dotnet-performance-wartbarkeit-stabilitaet
