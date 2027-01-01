# Verify Step

## Delivery evidence

In both modes, identify the required outcomes from the request, project rules, approved scope and risks before evaluating results. Distinguish step requirements from later release or merge gates. Routine work needs no extra verifier unless required.

For each claim, compare what is needed with what the evidence actually shows:

| Evidence | Next action |
|---|---|
| Current and sufficient | Reuse it unless a rule explicitly requires a fresh run. A phase change alone is not a reason to repeat it. |
| Partial | Keep what it proves. Check the uncovered behavior or caller. |
| Missing, stale or uncertain | Refresh only the affected evidence. |
| Failed or inconclusive | Stop dependent work. Fix within scope and recheck, or report the blocker. Never downgrade a failed requirement. |

Match the actual inputs, relevant dependencies, conditions, behavior and required source of proof. For example, editing an excluded PR draft does not invalidate an unchanged package check. Review the draft itself. A runtime dependency change can invalidate the same check even when the source diff is empty.

Check assertions against the requirement, even when the suite is green. Choose a check that would fail for the wrong behavior. For a fix, reproduce the defect before editing when feasible, then repeat the case. A run selecting zero tests is inconclusive.

Exercise what the user receives. For a package, confirm the consumer loads the extracted artifact, not the checkout. A build, source import or passing result that relies on unshipped files cannot establish delivery. Use authorized scratch space.

For required independent proof, reuse CI only if it covered the same contents and behavior and ran any explicitly required check. Otherwise run the designated independent check. If none is specified, give a fresh read-only verifier the exact target, acceptance criteria and allowed checks. Require observed results. Neither self-review nor a second opinion is independent execution. A verifier cannot waive required CI.

## Step completion

Full mode requires validation, testing and diff review for each step. Use current findings as you work. These are not separate tool rounds or reports.

- **Validate:** inspect each changed file in its final state. Reuse available post-edit reads only if still current. Verify paths, imports, APIs and impact on callers. Use [project commands](command-discovery.md) and safe configured hooks. Never stage files to trigger checks.
- **Test:** verify the expected behavior, a previously valid boundary, reachable errors and affected callers through the public interface. Without a framework, test directly.
- **Review the diff:** apply the scope and quality checks in [final review](#final-review) to this step. Include test changes.

Record each result once in the [owning record](persist-plan.md#transitions) for Full work or the handoff for Lightweight work. Include the action, tested revision or artifact, observed outcome and gaps. Link sanitized details when useful. Retain failure evidence. For skipped checks, state why and the remaining risk.

A pre-existing failure needs baseline evidence and a focused check. A narrow pass does not clear a required failure. Fix introduced issues and obtain current passes for required step checks before marking the step complete. Otherwise [record the blocker](persist-plan.md#transitions) and the next action. An unrelated optional gap alone does not block completion.

## Final review

Before claiming completion in either mode, assess the integrated result and requested handoff. This can follow verification in the same turn. Reuse a current diff review. Resolve conflicts between earlier findings and the final state.

- **Scope:** for edits, compare the actual diff against the starting worktree, not just HEAD. Include staged, unstaged, new and deleted files. Preserve unrelated user edits.
- **Quality:** confirm the combined changes meet requirements and preserve affected behavior. Check [project fit](code-quality.md), rule ownership, error handling, duplication, misleading comments, debug artifacts and relevant security, data and performance risks.
- **Tests:** check meaningful behavior and reachable failure paths. Reject weakened assertions or tests that exercise only implementation details.

For a requested PR draft, preserve the template, author content and disclosure rules. Put observed results, risks, gaps and rollout implications in existing fields. Use the [optional addendum](../examples/pr-review-addendum.md) only for missing information when the format permits it.

If any applicable requirement lacks current proof, **do not call the task done**. Report the impact and next check. Unavailable tooling does not make a required check optional. Distinguish implementation, verification and merge readiness. Withhold merge readiness until all required merge checks pass. A read-only review can finish with a negative verdict.

After any required triage, lead with the answer or outcome. Include what changed, what was checked, validation results and residual risks or uncertainty. Preserve machine-readable contracts. This is an example, not a required layout:

```markdown
Summary: [Outcome]
Verified: [Artifact, behavior and observed results]
Gaps: [Missing proof, risk and next action]
```
