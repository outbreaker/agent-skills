# Guide a Terminal Setup on the User's Own Machine

## Pace the work in single steps

- Give one step at a time and wait for the user's output before giving the next. A full runbook up front leaves the user executing changes whose effect nobody has checked yet.

- Say before each command block whether it only reads information or changes the system, and what it changes. The user should never have to ask afterward what a block did.

- Name the exact machine, container or shell each block belongs in, and how the prompt should look there. A block run in the wrong shell can look successful while changing nothing the step depends on.

- State the expected output or the value that means success before the user runs the block. Ask for that output back, not for a summary of it.

## Make command blocks paste safe

- Never put a command that switches shell, such as entering a container or an SSH session, in the same paste block as the commands meant for the new shell. Lines pasted across the switch get lost, so send the switch alone, confirm the new prompt, and only then send the rest.

- Keep each block short enough that its whole output fits in one reply. Split long installs from the check that verifies them, so the verification output is not buried.

- Prefer one chained line with `&&` for a sequence that must run together in one shell. Separate lines invite partial pastes that look like success.

- Read values such as IDs, group numbers and versions from the user's actual output instead of assuming the documented default. Distributions number the same group differently, and a guessed value fails silently later.

## Interpret the output before moving on

- Explain the returned output concretely, including which lines are harmless warnings and which line decides success. Headless systems print display and driver warnings that look like failures and are not.

- Distinguish a stale log from a current failure before diagnosing. Check timestamps and use a fresh restart with a narrow log window when old lines from an earlier start could explain what the user pasted.

- When output is missing or truncated, say what probably happened and ask for the single check line again. Do not restart the whole step or stack new changes on an unknown state.

- Verify the change took effect with a read back that shows the running state, such as the effective environment of a service or the device list inside a container. A config file existing on disk does not prove the service loaded it.

## Pause and resume cleanly

- When the user pauses, name what is already verified, what is still open, and the exact next step. Note anything that must stay running, such as a download session, and how to resume it if it stops.

- Resume from the verified state, not from the plan. Re-check the one value the next step depends on when time has passed or a restart may have intervened.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a single read only check script when several facts about the machine are unknown at once. One pasted output beats five rounds of single questions.
