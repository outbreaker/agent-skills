# Standards and sources — API Design

## Standards / frameworks

- OpenAPI Specification 3.1: contract-first description of HTTP APIs.
  https://spec.openapis.org/oas/latest.html
- RFC 9457 Problem Details for HTTP APIs (obsoletes RFC 7807):
  type/title/status/detail/instance, application/problem+json.
  https://www.rfc-editor.org/rfc/rfc9457
- RFC 9110 HTTP Semantics: methods, status codes, caching,
  conditional requests. https://www.rfc-editor.org/rfc/rfc9110
- JSON Schema: payload schemas referenced from OpenAPI.
  https://json-schema.org/
- GraphQL specification and schema design guidance: explicit
  nullability, deliberate mutations, deprecation directives,
  query cost/depth limits. https://spec.graphql.org/
- Semantic Versioning for API compatibility promises; deprecation
  and sunset headers (RFC 9745 / RFC 8594) for removals.
- OWASP API Security Top 10: object-level authorization, broken
  authentication, excessive data exposure, rate limiting.
  https://owasp.org/API-Security/
- Contract linting in CI (e.g. Spectral) and breaking-change
  detection (e.g. oasdiff) as executable style guide.

## Developer Intelligence MCP (entwickler.de) sources

- Designing APIs: patterns (API Conference Berlin):
  https://entwickler.de/reader/player/api-con-berlin-2024/designing-apis-patterns
- Error reporting for HTTP APIs (JAX):
  https://entwickler.de/reader/player/jax-2024/error-reporting-for-http-apis
- Patterns of API security (API Conference London):
  https://entwickler.de/reader/player/api-conference-london-2024/patterns-api-security
- Lightweight API governance (API Conference Berlin):
  https://entwickler.de/reader/player/api-con-berlin-2024/light-weight-api-governance
- Bullet-Proof APIs: OWASP API Security Top Ten (API Conference):
  https://entwickler.de/reader/player/apicon/owasp-api-security-top-ten

## Web sources

- RFC 9457 problem details, design guide:
  https://saizulamin.com/rfc-9457-problem-details-api-errors/
- Standardizing API errors with RFC 9457:
  https://edilec.com/blog/sofeng-11002/api-errors-rfc-9457-problem-details/
