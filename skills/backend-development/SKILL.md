# Backend Development

## When to use

Building or changing server-side code: APIs, services, workers,
integrations. Schema design itself belongs to database-design.

## Procedure

- Design the contract first (OpenAPI or equivalent); the spec is the
  source for implementation, tests and gateway validation.
- Use correct HTTP semantics: methods, status codes, and standardised
  error bodies (RFC 9457 Problem Details); distinguish validation,
  client and server errors.
- Authorise every object access server-side (ownership/tenant check
  in the query, fail closed); whitelist writable fields against mass
  assignment; never trust client-side checks.
- Validate all input at the boundary; parameterise queries; encode
  output for its context.
- Make unsafe operations idempotent (idempotency keys, deduplication)
  so retries are safe; set timeouts, bounded retries with backoff and
  circuit breakers on downstream calls.
- Follow Twelve-Factor: config from environment, stateless processes,
  backing services as attached resources, logs to stdout, graceful
  shutdown, dev/prod parity.
- Instrument before shipping: structured logs with correlation IDs,
  metrics (latency/errors/throughput), traces across boundaries;
  alert on symptoms (SLOs), not on noise.
- Test contract, authz (incl. cross-tenant access), idempotency and
  failure paths, not only the happy path.

## Challenge

- Challenges frontend-development and requirements-engineering when a
  requested API shape leaks internals, breaks idempotency or cannot
  be authorised safely; challenges database-design on query patterns
  that force N+1 or unbounded scans.
- Is challenged by security-review (OWASP API Top 10: BOLA, broken
  auth, property-level authz, resource consumption),
  software-architecture (boundaries, coupling) and test-architecture
  (contract and failure-path tests).
- Settles disputes with the contract, a load/failure test or a threat
  model entry — not with "the frontend needs it this way".

## Output

Contract diff, implementation, test evidence (incl. authz and retry
cases), observability added, and explicit notes on breaking changes
and versioning.

## Guardrails

- No secrets in code, logs or error responses; no internal IDs or
  stack traces exposed to clients.
- No unbounded queries, pagination-free list endpoints or missing
  rate limits on expensive operations.
- Never widen an endpoint's data exposure to satisfy one client;
  add a scoped field/endpoint instead.
- Stop and escalate on auth model changes or breaking contract
  changes without a versioning decision.
