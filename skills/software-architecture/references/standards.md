# Standards and sources — Software Architecture

## Standards / frameworks

- arc42 (12-section architecture documentation template, CC BY-SA):
  https://arc42.org/ — use as checklist, fill only what pays off.
- C4 model (context, container, component, code; diagrams as code):
  https://c4model.com/
- Architecture Decision Records (Nygard format: context, decision,
  status, consequences): https://adr.github.io/
- ISO/IEC 25010 quality model — vocabulary for quality goals and
  quality requirements (performance, security, maintainability, ...).
- ISO/IEC/IEEE 42010 — architecture description concepts (views,
  viewpoints, stakeholders) when formal documentation is required.
- Fitness functions / evolutionary architecture: encode constraints
  as automated checks (e.g. ArchUnit-style dependency rules, budgets)
  in CI instead of relying on documentation alone.
- Docs-as-code: architecture docs and ADRs live in the repo, versioned
  and reviewed like code; diagrams generated from text models.

## Developer Intelligence MCP (entwickler.de) sources

- arc42 documentation guidance (FutureTech):
  https://entwickler.de/reader/player/future-tech-2026/arc42-art-of-simple-software-architecture-documentation
- Better architecture decisions with principles (JAX London):
  https://entwickler.de/reader/player/jax-london-2026/better-architecture-decisions-with-principles
- C4 diagrams, pragmatic perspective (NL JUG):
  https://entwickler.de/reader/player/j-fall-2024/architecting-for-tomorrow-a-pragmatic-perspective-i-marcel-schutte
- Software architecture, AI and docs-as-code (W-JAX):
  https://entwickler.de/reader/player/w-jax-2026/softwarearchitektur-ki-docs-as-code-llms
- Teaching agents about architecture (Software Architecture Summit):
  https://entwickler.de/reader/player/software-architecture-summit-munchen-002/how-to-teach-your-agents-about-architecture-part-2

## Web sources

- arc42 vs C4, how to combine them:
  https://www.archyl.com/blog/arc42-vs-c4-model
- Example arc42 + C4 + ADR skill structure:
  https://github.com/analysis-aam/project-architect/blob/HEAD/skills-kit/universal/architecture-documentation-arc42/SKILL.md
