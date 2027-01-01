# Step Template

> For each coordinated step, copy the block to `steps/step-N.md`. Keep all ten fields. Reference shared facts and checks in `plan.md` instead of repeating them.

---

```markdown
# Step N: [Title]

> Status: PENDING | IN_PROGRESS | COMPLETED | BLOCKED
> Created: YYYY-MM-DD

## Goal
[One sentence describing what this step produces.]

## Prerequisites
- [Step N-1 completed — specific artifact exists, e.g. "`UserService` class created"]
- [Files to modify: `src/auth/validate.ts`, `src/auth/__tests__/validate.test.ts`]
- [Design: confirm approach with user before implementing (if design-sensitive)]

## Deliverables
- [What this step produces, e.g. "`validateEmail()` accepts an `options` parameter"]
- [After this step: `npm test -- --filter=validate` passes]

## Plan
- [ ] `edit` src/auth/validate.ts — add `options: ValidateOptions` parameter to `validateEmail()`
- [ ] `create` src/auth/__tests__/validate.test.ts — add focused happy-path and invalid-email coverage
- [ ] `run` `npm test -- --filter=validate` — expect 0 failures

## Quality Checklist
- [ ] Evidence-before-edit: target read [path], impact search [cmd or N/A], validation [cmd or skipped reason]
- [ ] Existing pattern / reuse checked: [path/search evidence]
- [ ] Contract understood: [inputs/outputs/errors/side effects]
- [ ] Risk reviewed: [none or risk categories]
- [ ] Mitigation recorded: [test/check/design constraint]

## Validation Checklist
- [ ] [Applicable check or overview reference, expected result and observation]

## Test Checklist
- [ ] [Behavior, test or direct check, result and any gaps. Justify `N/A`.]

## Implementation Notes
[Fill after implementation — what actually happened, surprises, deviations.]

## Files Changed
[List exact paths after implementation.]
```
