# Require Clarification

## Check for Active Plans

Before starting a Full plan, inspect the current worktree for existing plans and steps. Use the host's file tools or equivalent commands:

```bash
find plans -mindepth 2 -maxdepth 2 -name plan.md 2>/dev/null | sort
find plans -mindepth 3 -maxdepth 3 -path '*/steps/step-*.md' 2>/dev/null | sort
rg --hidden --no-ignore -n '^> Status:|^> Step status:|^\| Step .* \|' -g 'plan.md' -g 'step-*.md' plans
```

Compare the paths with their status records, including empty files. Inspect both inline and separate steps. If a writer is already active, [check ownership](persist-plan.md#state-ownership) and confirm whether to resume it or switch tasks. Do not infer permission to abandon it.

## Resolve only material gaps

Use the request, confirmed decisions, repository conventions, callers and tests first. Do not ask the user for facts you can verify.

- Ask when the answer changes scope, behavior, acceptance, design, compatibility, security or an irreversible action. Do not invent a decision or ask about speculative alternatives.
- Present viable options in plain language, explain the tradeoff and recommend one. Ask one focused question at a time, grouping only inseparable choices.
- Check each reply for a new constraint or unresolved decision. If a reply is ambiguous, ask about the specific gap. A request to proceed does not settle an unclear choice.

Stop when the outcome and acceptance criteria are clear. Do not ask for a second confirmation of approved scope. For Full work, present the [bounded](compact-plan.md) or [coordinated](create-plan.md) plan once for execution approval.
