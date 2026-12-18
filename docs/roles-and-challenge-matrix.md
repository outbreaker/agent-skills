# Roles and challenge matrix

Agents work in roles. Each role is a skill in `skills/`; the
orchestrator (Bo) assigns a role skill per task and a different
agent for the independent challenge. The implementer never reviews
their own work.

## Roles by phase

| Phase | Lead role (skill) | Challenged by |
|---|---|---|
| Discovery | requirements-engineering | software-architecture, test-architecture, security-review |
| Design | software-architecture | security-review, devops-platform, requirements-engineering |
| API contract | api-design | backend-development, frontend-development, security-review |
| UX | ui-ux-design | frontend-development, requirements-engineering |
| Implementation | software-development / backend-development / frontend-development / database-design | code-review, security-review, test-development |
| Test strategy | test-architecture | requirements-engineering, software-architecture |
| Test implementation | test-development | test-architecture, code-review |
| Security | security-review | software-architecture, devops-platform |
| Delivery | devops-platform | security-review, software-architecture |
| Documentation | technical-documentation | requirements-engineering, software-development |

## Challenge rules

- Challenges cite evidence: acceptance criteria, standards from the
  skill's `references/standards.md`, code, tests, or measurements.
  Preference alone is not a finding.
- The challenged role answers each finding: accept and fix, or
  rebut with evidence. Unresolved disagreements go to outbreaker
  with both positions and the evidence.
- One challenge round is the default. A second round only when new
  evidence can settle a material disagreement.
- outbreaker decides scope, risk acceptance, irreversible choices
  and production merges unless scoped autonomy was granted.
- `coder-local` works asynchronously step by step with one role
  skill as context; prompts stay compact. Gemini/OpenRouter are the
  independent reviewers; Groq is the fast challenger for compact
  reviews, NVIDIA NIM adds other model families, Cloudflare Workers
  AI is the reserve. Bo orchestrates and verifies.
