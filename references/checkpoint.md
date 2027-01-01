# Checkpoint

Every 2–3 completed steps, check whether the combined work introduced duplication, coupling or drift. Use [current evidence](verify-step.md#delivery-evidence). Check the remaining steps against the actual changes. If final review is due, cover these questions there instead of reviewing twice.

Fix only within the current writer's scope. For new work or an invalidated plan, [stop and revise](persist-plan.md#when-scope-changes) before editing.

## Dump Context Before Pause

Before pausing across sessions, write `plans/context.md` with the plan path and next action. For an inline step, point to Scope and Result rather than copying evidence. For separate steps use:

```markdown
# Session Context

> Last Updated: [YYYY-MM-DD HH:MM]

## Current Task
[One sentence]

## Completed Steps
| Step | Summary | Files Changed |
|------|---------|---------------|

## Current Step
**Step N: [Title]** — Status: [IN_PROGRESS|PENDING|BLOCKED]
- What was done
- Decisions made

## Key Learnings
- [Gotcha or pattern]

## Next Actions
1. [Ordered next steps]
```

Do NOT include full file contents, detailed diffs, or temporary analysis — reference paths only.

Continue with the next authorized step unless blocked, paused or awaiting a decision.
