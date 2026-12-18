# API Design

## When to use

An HTTP/GraphQL interface is designed, extended or reviewed, or a
breaking-change / versioning question must be decided.

## Procedure

- Design contract-first: OpenAPI 3.1 (or GraphQL SDL) in the repo is
  the source of truth; generate mocks, clients and docs from it.
- Model resources and operations from consumer use cases, not from
  database tables; consistent naming, plural nouns, no verbs in paths.
- Use HTTP semantics correctly: methods, status codes, idempotency
  (Idempotency-Key for unsafe retries), caching headers, ETags.
- One error model: RFC 9457 Problem Details
  (application/problem+json, stable type URIs, no internals leaked);
  validation errors list field-level details.
- Define pagination (cursor-based by default), filtering, sorting
  and rate limits in the contract, with examples.
- Version for breaking changes only; additive changes stay compatible.
  State deprecation policy and sunset headers before removing anything.
- Secure by design: authentication, scopes, object-level
  authorization, input limits; review with security-review role.
- Lint the contract in CI (e.g. Spectral rules) and test contract
  compliance; breaking-change detection on every PR.

## Challenge

- Challenges backend-development: table-shaped endpoints, chatty or
  over-fetching payloads, missing idempotency.
- Challenges frontend-development: consumer needs that would force
  breaking changes later; error states the UI cannot render.
- Challenges requirements-engineering: use cases without error,
  empty, permission or rate-limit behaviour.
- Is challenged by security-review (authz, abuse, data exposure),
  software-architecture (service boundaries, coupling via contracts),
  test-architecture (contract testability) and outbreaker (public
  API commitments and versioning cost).

## Output

Contract diff or new contract (OpenAPI/SDL) plus design note: use
cases, resource model, error catalogue, pagination/versioning
decisions, security scopes, breaking-change assessment, migration
path for consumers.

## Guardrails

- Never break a published contract silently; breaking changes need a
  new version and outbreaker's approval.
- No secrets, internal hostnames or stack traces in examples, errors
  or docs.
- Skills grant no permissions; publishing or deprecating a public
  API is outbreaker's decision.
