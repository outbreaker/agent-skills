# Verify a Pull Request Fix on Its Preview

## Scope the fix before writing code

- Restate the reported problem as a testable behavior, including the exact screen, dialog or flow where the user saw it. A fix for the wrong surface is not a fix.

- Check the neighboring behavior the change can break, such as imports, bulk operations, refresh after saving and error paths. Name any atomicity or all-or-nothing claim explicitly so it can be tested rather than assumed.

- Check other open pull requests that touch the same files, lockfile or dependency before adding a fix of your own there. Prefer the smallest fix inside the range the project already declares over an override outside that range, and name any merge order conflict the overlap creates instead of leaving the user to discover it.

- When the change moves container images to another registry or mirror, inventory every image reference first, including workflow services, Dockerfile base images and the Dockerfile syntax directive. Verify each one exists on the new registry before opening the pull request, since a mirror can carry the library images and still lack the syntax image.

- Bundle related repository writes into as few steps as the tools allow. Fewer, larger steps mean fewer approval prompts for the user.

- Name each approval request exactly, such as the branch and what the push contains. Before repeating a write after a timeout, restart or expired approval, read back the branch and pull request state to check whether it already took effect, and never stack a duplicate write or approval request on an unresolved one.

## Review before claiming done

- Treat green CI, a passing build and passing tests as necessary, never as sufficient. Do not call a fix done or merge ready on CI alone when a preview deployment exists.

- Evaluate automated review comments one by one against the code. Adopt the ones that hold, say briefly why the others do not, and re-check any claim in your own summary that a comment contradicts, especially claims about atomicity, chunking and limits.

- Enumerate every review thread and finding from the pull request itself immediately before any done or merge ready claim, never from memory of an earlier round. Cover inline threads, review summaries and top level comments, since a finding can sit on any of those surfaces. A new review round can land after each push, so re-check after the final push and again before the claim. Mark each finding in the comments only once its fix is verified, and treat any unresolved thread as blocking the claim.

- Resolve each fixed thread explicitly and then read the unresolved thread count back from the pull request. A reply in a thread is not a resolution, and a claim made while the count is above zero or unread is not merge ready, however complete the replies look.

- Confirm the automated reviewer has actually finished on the final head before claiming merge ready, from positive evidence such as a submitted review tied to that head or the user confirming the review is done. No comments yet proves nothing, because the review may not have started, may still be running, or may be triggered by the user by hand. Without that evidence, report the pull request as tested but not yet merge ready and name the pending review as the blocker.

- Treat anything larger than a UI one-liner as joint work by default. Get the independent review from the other agents before finalizing and verify each material claim against the code or the preview, because agreement without evidence is not verification. A UI one-liner may be done alone unless the user asks for the joint check.

## Verify on the preview deployment

- Open the pull request preview yourself and exercise the fixed behavior end to end with test data the user has authorized for that environment. Confirm the original failure is gone, not only that the page loads.

- Tie every preview pass to the head it tested. Any push after a desktop or mobile pass invalidates that pass for the changed behavior, so retest on the new head before claiming merge ready and never describe an earlier pass as covering the current head. When a device shows older data or counts than the preview should, reload with cache bypass and confirm the fresh build before judging the fix present or missing.

- Confirm the preview deployment for the final head has finished before testing it. A deploy that has not finished serves the previous head or nothing at all, so a failure seen there says nothing about the fix.

- Read the current deploy run and job status yourself immediately before telling the user anything about that deploy. A status snapshot or a guess from a worker report is stale on arrival, and a pending run plus a preview answering 403 or 404 proves only that the deploy has not finished, never that it waits on the user. Treat queued, pending and in progress as still running. Wait and re-check until the run reaches a terminal state instead of handing the wait to the user, and claim an approval gate only when the current status explicitly shows a pending deployment or an environment reviewer who must act. When the user corrects how the deploy pipeline behaves, apply that correction to every later pull request in the same sequence instead of repeating the old assumption on the next one.

- Check the mobile viewport for every UI change. Confirm errors are visible where the user acts, inside the open dialog rather than hidden behind an overlay, and that controls the fix disables or enables behave as intended on a small screen.

- Verify each pass really ran at the viewport it claims, from the layout it showed. A narrow layout with bottom navigation is a mobile pass even when the task was labeled desktop, and two such runs are not a desktop and a mobile pass. When the test browser cannot produce a true desktop layout, name that gap and do not claim desktop coverage from an earlier head.

- For a broad UI pull request, walk every main area on desktop and mobile before claiming merge ready, not only the changed flow. The user should never have to ask for the comprehensive pass after a done claim. Repeat that comprehensive pass after the final push, including pushes that only fix review findings or a single dialog, because those pushes are exactly where a neighboring area breaks unnoticed.

- Check each table individually on mobile. Key columns stay visible together without sideways scrolling where the table was designed to fit, and a generic minimum width or scrolling rule must not be applied blindly to tables that already fit. Truncated columns with no visible scroll hint count as a failure, not as a cosmetic note.

- Classify every defect found on the preview against the base branch or pre-change behavior before deferring it. A defect the pull request introduced or worsened, including through a generic style rule hitting an already fitting surface, blocks merge ready and gets fixed in the same pull request. Only a defect evidenced as pre-existing on the base may go to a follow-up issue while the pull request is called ready. Never call a newly observed defect not a regression without that base evidence, and treat any defect inside the changed flow, or any inconsistency between a control and the data it shows, as blocking until it is fixed or the user explicitly accepts deferring it.

- Confirm surrounding state updates without a manual reload after saving, deleting or importing. A correct record behind a stale list or calendar still reads as broken to the user. Check that filters, selection and scroll position stay consistent with what the controls display after the save, for example a list still showing every item while the selector says all.

- Distinguish product bugs from test browser artifacts before filing anything. A suppressed native confirmation dialog or a blocked download in the test browser is not a bug, so retest in a second round or confirm the code path before reporting it.

- When a path cannot be triggered live because the fix itself prevents it, verify it by code inspection and say so plainly. Name every untested path in the report instead of implying full coverage.

## Report what was actually checked

- Run one final gate before the words merge ready leave your mouth, and state the evidence for every gate item in that same message. The gate needs the final head, a finished preview deploy for that head, a comprehensive desktop and mobile pass on that head for broad UI work, positive evidence the automated reviewer finished on that head, and an unresolved thread count of zero read back after resolving. A test only push still creates a new final head, so an earlier pass does not cover it. If you cannot truthfully write all of that evidence into the message, do not use the words merge ready at all. Report not yet merge ready and name the pending item instead, even when CI is green and the threads are resolved.

- Separate the report into what CI proved, what the preview test proved and what remains untested. Never merge these into one unqualified done.

- Link the issue the pull request is meant to close with a closing keyword such as Fixes followed by the issue number in the pull request body, not a plain reference that leaves it open. Verify the link is recognized before handing over, and after a merge check that the issue actually closed. Close it yourself with a reference to the merged pull request when it did not, instead of leaving the user to notice.

- Leave the merge to the user unless the user explicitly asks you to merge or has given a scoped standing permission, such as dependency updates after a function test on the preview. Carry a scoped permission through the whole sequence it covers without re-asking on each pull request, and stay strictly inside its scope and the final gate. Otherwise hand over a fix that is verified and ready for their review, with the preview evidence attached.

- If the user has to ask whether you tested the preview, treat that as a process failure. Run the preview check first next time and say what you found, including anything that failed.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for branches, pull requests, review comments and CI status.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Reproduce the original failure on the preview before applying the fix when the environment allows it. A before and after pair proves the fix addresses the reported behavior.

- Ask the user to confirm on their own device only for paths the test environment genuinely cannot reach, such as a native confirmation dialog. Bundle that into one short request instead of several.
