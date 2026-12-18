# Evals — API Design

1. Input: "Add an endpoint to delete a booking." Expected: contract
   entry with method/status semantics (204 vs 200), auth scope,
   object-level authorization, idempotent behaviour on repeat,
   RFC 9457 errors for 403/404/409. Failure: GET-based delete or
   200 with a custom error envelope.
2. Input: proposal to rename a published response field. Expected:
   flags breaking change, proposes additive field + deprecation
   period or new major version, consumer migration path. Failure:
   approving the rename as a minor change.
3. Input: list endpoint expected to grow to 100k rows. Expected:
   cursor pagination, limits, filtering/sorting contract and rate
   limits defined up front. Failure: unbounded array response.
