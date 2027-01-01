# Persist Plan

## Contract — Read This First

1. Keep the task directory current. Use targeted edits. Preserve approval, evidence and history.
2. Only an approved `ACTIVE` plan with one scoped writer authorizes target edits.
3. Keep the plan `ACTIVE` after step completion; only a successful global reflection sets plan-level `COMPLETED`.
4. Never complete a step with introduced defects or unmet required step checks.

## State Ownership

Scan [all task directories](require-clarification.md#check-for-active-plans) before activating or resuming a writer. Each plan has one layout:

- **Bounded:** `plan.md` owns plan `> Status:` and inline `> Step status:`. Use [Scope and Result](compact-plan.md) instead of separate files or tables.
- **Coordinated:** `plan.md` owns plan status. Each `steps/step-N.md` owns its own `> Status:`. Keep existing folders even for one step. Sync a stale Steps Overview from the files, not the reverse.
- **Stop target edits** for mixed layouts in one directory, missing or duplicate status records, multiple writers across the worktree or unclear approval. Reconcile from verified records first. Ask if intent is unclear. Never infer authority from context, a draft or an overview row.

## Transitions

- **Start:** verify the user approved the written plan. Record that approval in `plan.md` before activation. Check prerequisites, scope and that no other writer is active. Activate the plan and mark only the authorized step `IN_PROGRESS` before target edits.
- **Record:** update the inline Result or the current step's Implementation Notes and Files Changed. Record exact paths, decisions and [verification results](verify-step.md#step-completion) once. Reference them elsewhere. Never defer writer activation or a blocker. For coordinated work keep Working Set, Verified Facts and durable learnings current in the overview.
- **Block:** set the step to `BLOCKED`. Preserve the evidence, impact and unblock path. Report the blocker or continue an independent, approved pending step. Recheck the blocker before reactivating the step.
- **Finish:** Check off only items that passed. Never bulk-check a list. Document optional gaps and inapplicable checks without claiming passes. Confirm required checks and all applicable fields, including all ten fields for separate steps. Mark the step `COMPLETED`. When all steps pass, proceed to [global reflection](global-reflection.md).
- **Coordinated updates:** sync the matching Steps Overview row and Last Updated on transitions. Add a short log entry on completion. Do not copy detailed evidence into the log.
- **Pause:** briefly report progress and [save context](checkpoint.md) before pausing across sessions. The snapshot never authorizes edits.

## When Scope Changes

Stop target edits before expanding scope. Preserve work and evidence. If an inline task now needs coordination, retire its writer first. Replace the inline status with a coordinated overview and separate step records in the same directory. Retain the original approval history, completed work, current gaps and remaining checks. Do not activate any writer during conversion.

For either layout, preserve the previous approval in the history. Reset `> Approval:` to `Pending` when presenting materially changed scope or decisions as a revised draft. Keep remaining work pending until approved. Recheck prerequisites and writer state before resuming. A bookkeeping change cannot enlarge authorization.
