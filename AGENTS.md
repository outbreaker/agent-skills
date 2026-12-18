# Rules for agents working in this repository

- Skills are instructions, not permissions. Never widen an agent's
  rights through a skill change.
- Keep `SKILL.md` short and imperative. Detail belongs in
  `references/`, loaded only when needed (the local agent's prompt
  budget is small: ~27 tok/s prompt eval).
- Every skill change updates `registry.yaml` (version bump) and, when
  behaviour changes, its `evals/`.
- No secrets, tokens, private hostnames or personal data in any file.
- Changes land via pull request with a short rationale; outbreaker
  reviews and merges unless he granted scoped autonomy for the change.
