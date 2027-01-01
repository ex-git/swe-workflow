# Resume Workflow

## Contract — Read This First

1. Read `plans/context.md` if present. Treat it as a snapshot, not authority.
2. [Scan the task directories](require-clarification.md#check-for-active-plans) even without context. Read relevant `plan.md` files. If several tasks are plausible, ask which to resume.
3. [Check ownership](persist-plan.md#state-ownership) across the worktree. Stop edits if statuses conflict, layouts are mixed or approval is unclear. Never silently abandon a writer.
4. Confirm `Open Questions` is `None.` and check `> Approval:` against the current written scope. `ACTIVE` is not proof of approval. If the record is missing, pending or unclear, stop target edits. Restore it from verified approval of this plan or ask the user to approve it.
5. Verify current files, prerequisites, decisions and branch-sensitive evidence. Ask about material discrepancies before changing direction.

## Find the resume point

- **Inline:** read `> Step status:`, Scope and Result in `plan.md`. No step file is expected.
- **Separate:** check statuses in `steps/step-N.md`, even for a single step. Read the current step and relevant dependencies. Trust step files over a stale Steps Overview and sync the overview.
- **Plan status:** a draft needs approval. Completed or archived plans have no active writer. Only resume execution on an approved `ACTIVE` plan.

| Step state | Action |
|---|---|
| IN_PROGRESS | Verify the sole writer, previous edits and remaining scope. Continue without redoing verified work. |
| PENDING | Start the next authorized step with satisfied prerequisites. |
| BLOCKED | Report the gap. Recheck before reopening or choose an independent approved step. |
| All COMPLETED | Run [global reflection](global-reflection.md) if the plan is still active. |

Orient the user briefly with the task, verified progress, blockers and next action. Continue [execution](execute-step.md) if authorized. If no plan exists, return to [clarification](require-clarification.md).
