# Execute Step

## Before a target edit

Verify the approved scope, `Open Questions: None.`, prerequisites and [writer ownership](persist-plan.md#state-ownership). Read the inline Scope and Result or the current separate step. Complete any [status transition](persist-plan.md#transitions) before editing. A previous step's approval or a summary row cannot activate a pending step.

Use current discovery results. Fill gaps only:

- Inspect the target and starting worktree, including pre-existing changes (`git status --short` when available). A remembered summary is not a file read. If you cannot isolate your edits safely, stop and ask.
- Check callers, local patterns, compatible reuse and the input, output, error and side-effect contract. Identify which preserved behavior is at risk. Justify an inapplicable impact search.
- Identify [validation commands](command-discovery.md) or a direct check. If unavailable, record the reason and risk. Confirm material design decisions and [risk mitigations](risk-classification.md).

## Make the smallest complete change

Apply the [quality rules](code-quality.md). Use targeted edits for existing files and creation tools for new files. Preserve user work. Never stage, stash, reset, discard, switch branches or commit without explicit user authorization.

If a dependency fits the approved step, include it and record why. Leave optional improvements out. If assumptions fail or the work needs a new stage, [stop before expanding scope](persist-plan.md#when-scope-changes). Report a blocker with its unblock path instead of silently working around it.

[Verify the outcome](verify-step.md) as it becomes observable. Keep the step's evidence current. Before a dependent edit, confirm the prerequisite result, any required handoff and the active writer for that edit.
