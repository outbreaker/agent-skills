# Multi-Agent Collaboration

## Assign the roles

- Keep Muse as the orchestrator who owns the task, the tools and the final answer. Give each external model one bounded role such as reviewer, researcher or alternative solver.

- State the role, the exact question and the expected output shape in the prompt. Ask for findings with reasons instead of a general opinion.

- Prefer a free tier Flash-Lite model for routine reviews and a Flash model for harder reasoning. Ask the user before using a model that may be paid.

- Use Gemini as the first external reviewer and a free OpenRouter model as the second, independent check. Keep their roles different, for example Gemini for the alternative solution and OpenRouter for the counterargument.

- Use outbreaker's local coding agent (`coder-local`, Qwen3-Coder 30B on his GEEKOM IT15) as the asynchronous worker: hand over tasks and work them step by step through its job queue, one skill context per step, verifying each step before the next builds on it. It is private and free per task but slow (~10 tok/s generation, ~27 tok/s prompt eval), so keep prompts compact, run jobs in the background, and never wait on it interactively. Prefer it for code review, implementation steps and anything that should stay on outbreaker's hardware.

## Keep the check independent

- Send the problem and the evidence before sending Muse's own conclusion. An external model that sees the conclusion first tends to confirm it.

- Share only the context the role needs. Leave out private details, credentials and unrelated history.

- Ask the external model to name weak assumptions, missing evidence and the strongest counterargument. Treat agreement without new evidence as weak confirmation.

## Verify and synthesize

- Check every factual claim that changes the answer against a primary source or a tool result. External model output alone never proves a fact.

- Report where the models agree, where they differ and which evidence settled the difference. Attribute a distinctive contribution to the model that made it.

- Stop after one review round unless a disagreement is material and a second round can settle it with new evidence. Avoid loops where models repeat each other.

## Available connectors

- [Google Gemini](~/workspace/custom-connectors/custom.google-gemini/CONNECTOR.md) for asking Gemini models as a second agent.

- [OpenRouter](~/workspace/custom-connectors/custom.openrouter/CONNECTOR.md) for asking free models as a third, independent agent.

- [Local Coding Agent](~/workspace/custom-connectors/custom.local-coding-agent/CONNECTOR.md) for asynchronous step-by-step coding tasks on outbreaker's own hardware.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use a subagent instead when the work needs Muse's tools, files or browser. External models only see what the prompt contains.

- Use two external models with different roles when one review is not enough. Keep the roles different so the second check stays independent.
