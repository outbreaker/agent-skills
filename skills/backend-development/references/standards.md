# Standards — Backend Development

Detail behind `SKILL.md`; load only when needed.

## API design

- Contract-first: OpenAPI spec reviewed before code; lint the spec in
  CI; consumer-driven contract tests guard compatibility.
- Consistent resource naming, HTTP methods/status codes, pagination,
  filtering and sorting conventions across endpoints.
- Errors as RFC 9457 Problem Details (`type`, `title`, `status`,
  `detail`, `instance`); machine-readable codes for client logic.
- Version explicitly; additive changes preferred, breaking changes
  need a new version and a deprecation window.

## Security (OWASP API Security Top 10, 2023)

- API1 Broken Object Level Authorization: check ownership on every
  request that carries an object ID; scope queries to the caller so
  a missing check fails closed.
- API2 Broken Authentication: standard OAuth2/OIDC, short token
  lifetimes, no credentials in URLs.
- API3 Broken Object Property Level Authorization: whitelist
  readable/writable fields; `additionalProperties: false` in specs.
- API4 Unrestricted Resource Consumption: rate limits, payload size
  caps, pagination, timeouts.
- API5 Broken Function Level Authorization: role checks on admin
  functions, deny by default.
- API7 SSRF: allowlist outbound targets; API8 misconfiguration:
  hardened defaults, no debug endpoints; API10 unsafe consumption:
  validate third-party API responses like user input.

## Resilience and operations

- Idempotency keys on state-changing endpoints; server-side dedup
  store; retries only where idempotent, with exponential backoff and
  jitter; circuit breakers and bulkheads around downstreams.
- Twelve-Factor: one codebase, declared dependencies, config in
  environment, backing services as attached resources, strict
  build/release/run separation, stateless processes, port binding,
  concurrency via process model, disposability (fast start, graceful
  shutdown), dev/prod parity, logs as event streams to stdout,
  admin tasks as one-off processes.
- Observability: structured logs, metrics and distributed traces
  joined by correlation/trace IDs; monitor auth failures and
  ID-scanning patterns as security signals.

## Sources

Internet:

- OWASP API Security Top 10 (2023):
  https://api-security.owasp.org/editions/2023/en/0x11-t10/
- OWASP API Security Project: https://owasp.org/projects/api-security-project
- Twelve-Factor App overview:
  https://www.redhat.com/en/blog/12-factor-app?ref=hackernoon.com?ref=hackernoon.com

Developer Intelligence MCP (entwickler.de), queried 2026-12-18:

- API-Design, Grundprinzipien und Best Practices (Java Magazin):
  https://entwickler.de/reader/reading/java-magazin/2.2022/ca2162f70a5315bf16773b1a
- API Design Review, Tipps aus der Praxis (JAX):
  https://entwickler.de/reader/player/jax-2023-002/api-design-review-tipps-aus-der-praxis
- Idempotenz ermöglicht stabile APIs (PHP Magazin):
  https://entwickler.de/reader/reading/php-magazin/1.2026/a69a45f2717185ef04e90b25
- Twelve-Factor App in der Cloud (JAX):
  https://entwickler.de/reader/player/w-jax-2024/twelve-factor-app-cloud
- OWASP API Security Top Ten (API Conference):
  https://entwickler.de/reader/player/apicon/owasp-api-security-top-ten
