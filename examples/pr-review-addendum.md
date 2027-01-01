# Optional PR review evidence

Preserve the repository's template, required fields, existing author notes and disclosure rules. Update only the requested PR description. Never replace the template file. Do not post or merge without explicit authorization.

Put results in existing fields first. Append only material information that has no suitable field and only if the format permits it. If evidence cannot fit, report it separately in the handoff.

```markdown
### Additional review evidence

- **Changed behavior:** [What ran on which revision or artifact, and what happened.]
- **Preserved behavior:** [Caller or invariant at risk and observed result.]
- **Trade-offs and rollout:** [Material compatibility, migration or rollback notes.]
- **Gaps:** [Failed, missing or inconclusive checks, impact and next action.]
```

Remove placeholders, inapplicable lines and duplicates. Link sanitized evidence when useful. If a required merge check lacks a current pass, say **not ready to merge**. A command name or checked box is not proof.
