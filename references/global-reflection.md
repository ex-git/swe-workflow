# Global Reflection

Only this review may close a Full plan. Start with an `ACTIVE` plan, all execution steps `COMPLETED` and no active writer. A completed step alone does not prove the combined outcome.

1. Confirm the current plan matches the approved work. For an inline step, check Scope and Result. For coordinated work, reconcile every step's ten fields with the overview, changed paths, decisions and log. Resolve conflicting records before proceeding.
2. Apply the [final review](verify-step.md#final-review) to the combined diff and handoff. Check interactions across steps and whether a maintainer could safely change the result. Use existing [delivery evidence](verify-step.md#delivery-evidence) where it still applies. Inspect any final contents not yet verified.
3. Keep the plan `ACTIVE` while a required gap remains. Record material optional gaps without treating them as passes.

| Finding | Action |
|---|---|
| Critical security or data-loss risk | Stop and report it. Wait for user direction. |
| Missing required proof | Obtain it or report the blocker, impact and next action. |
| Target fix inside approved scope | Reopen the inline step or create an authorized fix step in a coordinated plan. Confirm the sole writer before editing. Recheck the fix, persist the result and repeat reflection. |
| Expanded scope | [Stop and revise the plan](persist-plan.md#when-scope-changes) before editing. |

Only when all applicable requirements pass, record the review under Final review (inline) or Implementation Log (coordinated). Set the plan to `COMPLETED` and update Last Updated if present. Completion does not authorize staging, committing or publishing.
