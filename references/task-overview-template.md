# Task Overview Template

> For coordinated Full work, copy the block to `plan.md`. Keep step details in `steps/step-N.md`.

---

```markdown
# Plan: [Task Name]

> Status: DRAFT | ACTIVE | COMPLETED | ARCHIVED
> Approval: Pending
> Created: YYYY-MM-DD
> Last Updated: YYYY-MM-DD

## Goal
[One sentence describing what "done" looks like.]

## Assumptions
- [What we're taking for granted — verify or make explicit. Label unverified repo claims here until evidence moves them to Verified Facts.]

## Open Questions
None.

## Spec-Lite
> Fill for ambiguous, high-risk, user-facing, API, schema or behavior-heavy work. Otherwise write `N/A — covered by Goal, Deliverables, and Validation.`

### Acceptance Criteria
- [ ] [Observable behavior or outcome that must be true.]

### Non-goals
- [What is explicitly out of scope.]

### Edge Cases
- [Important boundary/failure case, or `N/A`.]

## Design Decisions
> Decisions about UX, schema shape, component structure, or API contract.
> Each must be confirmed by the user before execution begins.
> Write `None — no design-sensitive changes.` if the task is purely logic/config.

| Decision | Options Considered | Chosen | Confirmed |
|----------|--------------------|--------|-----------|
| [e.g. User list layout] | [Table vs Card grid] | [Table — matches /admin pages] | [yes/no] |

## Steps Overview
| Step | File | Status | Goal |
|------|------|--------|------|
| Step 1 | `steps/step-1.md` | PENDING | [One-line goal] |
| Step 2 | `steps/step-2.md` | PENDING | [One-line goal] |
| Step 3 | `steps/step-3.md` | PENDING | [One-line goal] |

## Validation Commands

| Purpose | Command | Source | Required? |
|---|---|---|---|
| Typecheck |   |   |   |
| Lint |   |   |   |
| Test |   |   |   |
| Build |   |   |   |

## Context & Learnings
### Key Decisions
- [Decision]: [Rationale]
### Gotchas & Warnings
- [Warning]: [What to watch out for]

> Append only. Never delete or rewrite existing entries below — only add new rows/facts as steps complete.
### Working Set
| Path | Role in this task | Evidence |
|------|-------------------|----------|
| [path] | [why this file matters] | [read/rg/test/config check used to verify] |
### Verified Facts
- [Fact] — verified by [tool/read/search/config], [date or step].

## Implementation Log
| Date | Step | Summary |
|------|------|---------|
```
