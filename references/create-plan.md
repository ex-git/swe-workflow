# Create Plan

Use this guide for coordinated Full work. For one bounded outcome, use the [compact plan](compact-plan.md). Separate steps represent dependent outcomes, staged rollouts or durable handoffs, not repeated checks or reporting for the same deliverable.

## Establish the scope

Use the facts already verified. [Resolve blocking decisions](require-clarification.md) before writing a plan. If you cannot define independently verifiable outcomes, return to discovery or ask the smallest blocking question. A draft is not permission to edit targets.

- Inspect only missing targets, callers, tests, configuration and conventions. Before proposing new code, check for compatible equivalents. Record supporting paths and observations in Working Set and Verified Facts.
- Confirm UX, schema and API choices. For broad refactors, domain logic or boundary changes, apply the [design quality prompts](code-quality.md) and document material tradeoffs.
- Check the full impact of a shared value. For version changes, search every occurrence, including SKILL.md, package.json, CHANGELOG.md and README.md. For renames, schema or configuration changes, check callers, migrations, generated types, examples and tests as applicable.
- Identify [required checks](command-discovery.md) and which outcome each proves. Plan a focused failing or protective test for a clear behavior change, bug fix or refactor when a test framework exists.

## Write one coordinated plan

Create a unique `plans/<YYYY-MM-DD>-<slug>/` directory and its `steps/` subdirectory. Use the template blocks as written, replacing placeholders and examples with project facts.

1. Copy the [overview](task-overview-template.md) to `plan.md`. Start at `DRAFT` with `Open Questions` exactly `None.`. Record assumptions separately from facts. Fill Spec-Lite for ambiguous, high-risk, user-facing, API, schema or behavior-heavy work. Otherwise justify `N/A`. Record confirmed design decisions or state that none apply.
2. Copy the [step template](step-template.md) to each `steps/step-N.md`. Include every step in dependency order, initially `PENDING`. Each must deliver a vertical slice across the necessary layers. Give prerequisites, authorized paths, observable results, risks and mitigations. Each action names a capability, path or query, and specific change or check.
3. Keep shared commands and facts in the overview. Refer to them from steps. Record step-specific results where they occur, not in a second validation report. Leave execution results pending until observed.

## Approval

Check the written overview and step files for consistency, complete scope, supported assumptions and testable outcomes. Present the plan once for approval. This is the sole routine pre-execution approval. Do not reconfirm settled scope. When the user approves the written plan, replace `> Approval: Pending` in `plan.md` with who approved which scope and when. Then [activate only the first eligible writer](persist-plan.md#transitions).
