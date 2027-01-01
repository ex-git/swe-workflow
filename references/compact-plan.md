# Bounded Full plan

Use this for one outcome without staged delivery or coordination. Keep the normal Full gates. Use only `plans/<YYYY-MM-DD>-<slug>/plan.md`. Copy this block, not a second overview or step template.

```markdown
# Plan: [outcome]
> Status: DRAFT
> Step status: PENDING
> Approval: Pending

## Open Questions
None.

## Scope
- Goal and limits: [observable result, affected paths and exclusions]
- Approach: [actions, verified prerequisites, decisions and material risks]
- Checks: [commands or actions, expected results, protected behavior and required independent proof]

## Result
- Files changed: Pending
- Evidence: Pending
- Blockers and next action: None
- Final review: Pending
```

1. Check for existing work first. Resolve material choices, inspect targets and discover commands. Present the written scope for approval once. A draft never authorizes edits.
2. After the user approves, record approval and check for [conflicting writers](persist-plan.md#state-ownership) before activation. On conflict, leave the step pending. Otherwise set the plan to `ACTIVE` and the inline step to `IN_PROGRESS` before target edits. Work only within the approved scope.
3. [Verify the result](verify-step.md). Update Result with paths, actual checks, tested contents, results and gaps. If blocked, set the step to `BLOCKED` and record how to unblock it. Keep the plan active. For a new stage or expanded scope, [stop and revise the plan](persist-plan.md#when-scope-changes).
4. After required step checks pass, mark the step `COMPLETED`. Apply [global reflection](global-reflection.md) before closing the plan. Record evidence once. No mirrored status table, separate checklists or running log.
