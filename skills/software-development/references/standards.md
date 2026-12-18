# Standards — Software Development

Detail behind `SKILL.md`; load only when needed.

## Clean Code and SOLID

- Intent-revealing names, short functions, one level of abstraction
  per function, no duplication (DRY), comments explain *why*, not
  *what*.
- SOLID: single responsibility (one reason to change), open/closed
  (extend without modifying stable code), Liskov substitution
  (subtypes honour the base contract), interface segregation (small
  focused interfaces), dependency inversion (policy depends on
  abstractions, details plug in).
- KISS/YAGNI counterweight: apply principles where change is likely;
  a one-off script does not need layers.
- Boy-scout rule within scope: leave touched code cleaner, but keep
  unrelated refactors in their own PR so reviews stay checkable.

## Quality gates

- Formatter + linter + static analysis in pre-commit and CI; the
  machine checks style so humans review logic.
- Tests: fast unit tests for logic, integration tests at IO
  boundaries, few end-to-end tests for critical flows (test pyramid).
  Arrange-Act-Assert, one behaviour per test, descriptive names.
- Definition of Done: criteria met, tests green, docs/ADR updated
  when behaviour or interfaces change, no new warnings, rollback
  considered.
- AI-generated code meets the same bar as human code; the author
  agent owns verification, not the model that suggested it.

## Sources

Internet:

- SOLID overview (Martin's principles, origins):
  https://en.wikipedia.org/w/index.php?title=SOLID&mobileaction=toggle_view_mobile
- SOLID with examples: https://noalabs.org/design-patterns/solid-principles

Developer Intelligence MCP (entwickler.de), queried 2026-12-18:

- Clean Code in PHP, Grundprinzipien und Merkmale (PHP Magazin):
  https://entwickler.de/reader/reading/php-magazin/2.2023/aa23c05bc1ebd14d6d15ab29
- Gute Teststruktur, Triple-A (Entwickler Magazin):
  https://entwickler.de/reader/reading/entwickler-magazin/1.2018/7e3d26abfe35313857d3f7e0
- Software Craftsmanship / Clean Code (Entwickler Magazin):
  https://entwickler.de/reader/reading/entwickler-magazin/1.2021/492b554951cdc097ff1036c7
- Code Reviews und Shared Code Ownership (Windows Developer):
  https://entwickler.de/reader/reading/windows-developer/3.2017/c5e6b6755a0f211315a6b727
- Steuerung von Coding-Agenten (JAX):
  https://entwickler.de/reader/player/w-jax-2026/agentic-software-modernization
