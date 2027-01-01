---
name: swe-workflow
description: >-
  REQUIRED for every code-related task. Read SKILL.md before acting, then start
  the reply with workflow triage. Use `Workflow mode: Lightweight — <reason>;
  success: <outcome>; plan: no.` for clear localized changes and read-only
  review or discovery. Use the Full triage block and persisted plan for risky,
  coupled, cross-session, or contract-changing implementation. Escalate from
  Lightweight before target-file edits when discovery reveals Full-mode risk.
  Focused delegated agents follow Delegated Mode instead.
license: MIT
compatibility: Requires file read/search/edit capabilities; shell and Git are recommended for validation.
metadata:
  version: "1.15.0"
  author: "Evan Xu"
---

# SWE Workflow

> Every code task starts with workflow triage. Bounded work stays lightweight; risky or coordination-heavy implementation uses a persisted plan.

## Contract

1. **Triage first.** Start the first reply to a code-related task with one of these declarations:
   ```text
   Workflow mode: Lightweight — <reason>; success: <outcome>; plan: no.
   ```
   ```text
   Workflow mode: Full
   Reason: <one sentence>
   Success criteria:
   - <what done means>
   Plan needed: yes
   ```
   If an exact machine-readable contract permits no extra text, follow that contract instead of adding a plain-text triage prefix. Include triage fields only when the schema permits them.
2. **Lightweight is the default** for clear localized changes, bounded investigation, and read-only reviews or discovery—even when many files must be inspected. It uses the Behavioral Guards but no persisted plan.
3. **Full is required before implementation** when work is risky or hard to reverse; changes API/schema/migration/security/configuration contracts; couples multiple subsystems; is a broad refactor/migration/cleanup; needs durable multi-session or multi-agent coordination; remains materially ambiguous after bounded discovery; or the user requests a plan. File count alone is a signal, not a trigger.
4. **Escalate before target-file edits.** Lightweight discovery may gather evidence first. If Full criteria emerge, stop before mutating task files, declare Full mode, clarify decision-critical questions, create the plan, and then resume. If edits already began, preserve the verified state and escalate before expanding scope.
5. **Pre-edit gate (Full mode).** Require an approved `ACTIVE` plan under `plans/<YYYY-MM-DD>-<slug>/`. Record approval of the written plan in `plan.md` before activation. Before each target edit, confirm the sole `IN_PROGRESS` writer in the worktree authorizes that edit. The overview cannot activate a separate step. Discovery and plan bookkeeping may precede authorization.
6. **Size the plan by coordination, not verification risk.** For one bounded outcome use only [plan.md](references/compact-plan.md) with `> Step status: IN_PROGRESS` when authorized. Tests and a PR draft for that outcome are not separate stages. For dependent outcomes, staged rollouts or durable handoffs use [separate steps](references/create-plan.md) with `> Status: IN_PROGRESS` in the current step file. Keep existing layouts unless scope requires expansion. Both forms require the same approval, checks and final review.
7. **Clarification gate (Full mode).** Ask only decision-critical questions that repository evidence cannot answer. A valid plan has `Open Questions: None.`; the plan approval is the sole routine pre-execution approval.
8. **Step completion.** Fix introduced defects and satisfy required step checks or mark the step `BLOCKED`. Independent read-only work may run concurrently.

## Delegated Mode

When **all** of the following are true, skip triage/plan/pre-edit gate:

1. Task assigned by another agent or orchestrator (not an open-ended user request)
2. Explicit scope, success criteria, or acceptance contract received
3. Operating in a focused role (implementer, reviewer, analyst, etc.)

Follow the Behavioral Guards and [quality rules](references/code-quality.md). Stay in scope, escalate unapproved choices and return an [evidence-backed handoff](references/delegated-guards.md#handoff-content).

## Statuses

**Plan-level** (`plan.md`): `DRAFT` → `ACTIVE` → `COMPLETED` → `ARCHIVED`
**Step-level** (inline in `plan.md` or in `steps/step-N.md`): `PENDING` → `IN_PROGRESS` → `COMPLETED` | `BLOCKED`

Only [global reflection](references/global-reflection.md) can close an active plan after all its steps pass.

## Behavioral Guards

1. **Evidence first** — Choose the next action by what is missing. Resolve a material unknown, advance authorized work, meet an outstanding requirement or preserve necessary state. Skip actions that add nothing. Distinguish verified facts from assumptions and unknowns.
2. **Before editing** — define success. Inspect current targets and search callers of shared behavior. Identify required checks, including applicable CI requirements, or explain the gap. Stop discovery when the target, impact, constraints and checks are clear.
3. **Execution efficiency** — Batch independent reads and checks when safe and supported. Otherwise work sequentially. Use available tools or short scripts for predictable sequences. Preserve each result and stop dependent work on failure.
4. **Simplicity** — prefer deletion, standard features, existing helpers, then the smallest safe implementation. Check compatibility before reuse. Never trade safety, accessibility or requirements for brevity.
5. **Scope** — protect existing work. Follow local conventions. Do not copy defects or make unrelated changes.
6. **Quality** — Do not duplicate business rules or add speculative abstractions, options or dependencies. DRY does not justify extra refactoring. Identify the regression surface and test changed and preserved behavior.
7. **Design** — confirm material choices with the user. Honor agreed decisions and project constraints.
8. **Delivery** — Add focused tests for new code and fixes. Verify the actual deliverable. Reuse current evidence for [matching claims](references/verify-step.md#delivery-evidence). Refresh affected checks when inputs, dependencies, conditions or coverage change or are uncertain. Honor required reruns. In both modes, obtain independent proof for material risk or when the user or project requires it. Your own checks do not count as independent. Apply [final review](references/verify-step.md#final-review). Report unmet requirements instead of claiming completion. Cite actual results and gaps. Preserve PR templates and author content.
9. **STE-inspired writing (mandatory)** — use this style in all agent-authored prose. Use short, direct sentences. Use one main idea per sentence. Use consistent terms. Name the referent when `it`, `this`, or another reference could be ambiguous. Apply the rule to answers, handoffs, plans, reports, documentation, comments, and docstrings. Preserve the meaning of normal programming terms, identifiers, code, commands, paths, quotations, generated content, third-party content, and exact formats. Do not claim formal ASD-STE100 compliance. Do not rewrite unrelated prose only to apply this rule.
10. **Answer first** — after the required triage, lead with the answer or outcome. Include material evidence, validation, uncertainty, caveats, and residual risks. Remove repetition and unnecessary narration, but do not omit material findings. Use headings, lists, tables, and evidence labels only when they improve clarity. Preserve exact JSON and other machine-readable contracts.

## Full Workflow Phases

Phases are checkpoints, not a script. Load a reference only for a decision, required format or check not already covered by current guidance. Never skip a gate.

- **Clarify and plan:** [check existing work](references/require-clarification.md#check-for-active-plans), resolve material questions and use the layout in rule 6.
- **Execute and verify:** [work within scope](references/execute-step.md), verify the actual deliverable and [persist transitions](references/persist-plan.md#transitions) one step at a time. Record each result once.
- **Reflect:** [checkpoint](references/checkpoint.md) every 2–3 completed steps and save context before a pause. Review the integrated result before closing the plan.
- **Resume:** [verify persisted state](references/resume-workflow.md) against the workspace before continuing.

For missing details, consult [commands](references/command-discovery.md), [risks](references/risk-classification.md) or [project setup](references/project-agents-template.md).
