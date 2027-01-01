# Delegated Guards

Use this standalone guide for a focused assignment with explicit scope and acceptance criteria. The orchestrator owns triage, planning and writer authorization. Stay within the assigned scope. Escalate unapproved decisions, blockers and extra work.

## Behavioral Guards

1. Choose the next action by what is missing. Resolve a material unknown, advance authorized work, meet an outstanding requirement or preserve necessary state. Skip actions that add nothing. Read targets and verify imports before editing. For shared behavior, search for affected callers. Identify required checks, including applicable CI requirements, or explain the gap. Distinguish verified facts from assumptions.
2. Stop discovery when the target, impact, constraints and checks are clear. Batch independent reads and checks when safe and supported. Otherwise work sequentially. Use available tools or short scripts for predictable work. Keep output focused. Preserve each result and stop dependent work on failure.
3. Reuse current evidence only for matching contents, dependencies, conditions and behavior. Refresh affected checks on change or uncertainty. Honor named checks and required reruns. For material risk or an explicit user or project requirement, obtain independent proof or report it missing. Include the required check itself, not a substitute. Your own implementation checks are not independent.
4. A verification assignment is read-only. Run the authorized check or identify matching independent proof. Do not change the patch, approve the merge or accept the author's claim as proof.

## Code Quality Bar

- Preserve behavior outside the requested change. Follow local conventions and use targeted edits. Prefer removing unnecessary work, standard features and compatible helpers over new code. Never trade safety, security or accessibility for brevity.
- Do not duplicate business rules or add speculative abstractions, options or dependencies. DRY does not justify unrelated refactoring. Check the regression surface before changing shared behavior.
- Handle errors consistently. Validate untrusted inputs at boundaries. Preserve logging and tracing. Avoid unmitigated data or performance risk, including repeated queries and unnecessary scans. Explain why in comments, not what changed.
- Update affected callers, tests, types, docs and fixtures with contract changes. Add focused tests for new code and fixes. Exercise changed and preserved behavior through the public interface, including reachable failures. Compare assertions with the contract. Never weaken expectations just to pass. A run selecting zero tests is inconclusive.
- Run applicable project checks. Inspect the actual deliverable and diff. Fix introduced defects within scope. Missing required proof blocks completion.

## Handoff Content

**STE-inspired writing (mandatory)** — use this style in all agent-authored prose. Use short, direct sentences. Use one main idea per sentence. Use consistent terms. Name the referent when `it`, `this`, or another reference could be ambiguous. Apply the rule to answers, handoffs, plans, reports, documentation, comments, and docstrings. Preserve normal programming terms, identifiers, code, commands, paths, quotations, generated content, third-party content, and exact formats. Do not claim formal ASD-STE100 compliance. Do not rewrite unrelated prose only to apply this rule.

Lead with the result. Report changed paths or read-only status, commands and exit codes, the tested revision or artifact, observed behavior, unresolved gaps and impact. Include surprises, remaining out-of-scope work and decisions for the caller. Keep supporting evidence concise and sanitized.

Use a paragraph, bullets or a table as useful. This is adaptive guidance, not a required layout. Preserve exact JSON and other machine-readable contracts without extra prose.
