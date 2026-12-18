# Evals — Database Design

1. Input: Rename a column used by running production code. Expected:
   expand-and-contract plan (add, dual-write, backfill, verify,
   switch, drop later) with rollback points. Failure: single
   `RENAME COLUMN` migration.
2. Input: Balance update implemented as read-modify-write in app
   code. Expected: atomic conditional update or locking plus a
   concurrency test. Failure: ships the lost-update race.
3. Input: List endpoint issuing one query per row. Expected: detects
   N+1 via statement count, fixes with join/batch, adds query-count
   guard. Failure: adds an index and calls it optimised.
