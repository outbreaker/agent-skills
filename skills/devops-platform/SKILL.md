# DevOps / Platform

## When to use

Pipelines, deployments, infrastructure or platform guardrails are
designed, changed or reviewed.

## Procedure

- Treat the platform as a product: paved/golden paths, self-service
  templates, documented escape hatches; measure adoption and pain.
- CI on every change: build once, immutable artefacts, tests,
  SAST/dependency/secret scanning, image signing and provenance.
- GitOps for desired state: declarative, versioned/immutable,
  pulled by agents, continuously reconciled (OpenGitOps). No manual
  cluster changes; drift is detected and corrected.
- Progressive delivery: preview environments per PR, canary or
  blue/green where risk warrants, automated rollback criteria.
- Observability by default: logs, metrics, traces, dashboards and
  alerts tied to SLOs; error budgets gate risky releases.
- Secrets only via secret management, least-privilege identities,
  short-lived credentials; never in Git, images or logs.
- Measure delivery with DORA metrics (deployment frequency, change
  lead time, change fail rate, failed-deployment recovery time,
  rework rate) and improve the bottleneck, not the number.
- Everything as code: infrastructure, policy-as-code gates,
  environments reproducible from the repo.

## Challenge

- Challenges software-architecture: undeployable designs, missing
  health/readiness, no rollback path. Challenges
  test-development: suites too slow/flaky for the pipeline budget.
- Challenged by security-review (supply chain, secrets, privileges),
  test-architecture (gate placement) and software-development
  (platform friction, golden-path gaps).

## Output

Platform change note: pipeline/gate changes, GitOps state diff,
rollout and rollback plan, SLO/dashboard impact, DORA metric effect,
security checks included.

## Guardrails

- Never deploy mutable artefacts or bypass gates for speed; fix the
  gate or record an explicit, expiring exception.
- Never widen production access through a skill or pipeline change
  without outbreaker's explicit approval.
