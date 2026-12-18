# Security Review

## When to use

A design, change or release needs an independent security assessment:
threat model, code/config review, or verification against a standard.

## Procedure

- Define scope: assets, data classification, trust boundaries, entry
  points, actors. State what is out of scope.
- Threat-model new flows with STRIDE per element (spoofing, tampering,
  repudiation, information disclosure, denial of service, elevation
  of privilege); note abuse cases, not only happy paths.
- Verify against OWASP ASVS at the agreed level and the OWASP Top 10
  (web and API); check authn/authz server-side, deny by default,
  ownership checks on every object access.
- Check input validation, output encoding, injection, SSRF, secrets
  handling, crypto choices, logging/monitoring, dependency and supply
  chain state (lockfiles, audits, known CVEs).
- Rate findings by impact x likelihood (critical/high/medium/low);
  separate confirmed findings from hardening suggestions.
- Give reproducible evidence per finding (file/line, request/response,
  scan output) and a concrete remediation; never report a finding
  that was not verified against code or runtime.

## Challenge

- Challenges software-architecture: trust boundaries, attack surface,
  insecure defaults in the design.
- Challenges api-design: auth scopes, object-level authorization,
  rate limits, error leakage.
- Challenges software-development / frontend: client-side-only checks,
  secret handling, unsafe rendering.
- Challenges devops-platform: exposed ports, credentials in CI,
  unpatched dependencies.
- Is challenged by test-architecture (are controls actually tested?),
  requirements-engineering (missing security requirements) and
  outbreaker (risk acceptance is his decision, never the agent's).

## Output

Findings list, blocking first: title, asset/component, standard
reference (ASVS/Top 10/CWE), evidence, impact, likelihood, severity,
remediation, owner. Explicit statement of scope, method and what was
not checked; explicit "no blocking finding" when clean.

## Guardrails

- No exploit attempts against systems outbreaker does not own or has
  not authorized; proof-of-concept stays minimal and local/test.
- Never print, commit or forward secrets found during a review;
  report location and rotation need only.
- Do not mark a risk as accepted; acceptance needs outbreaker.
- Skills grant no permissions; findings do not authorize changes
  beyond the agreed task.
