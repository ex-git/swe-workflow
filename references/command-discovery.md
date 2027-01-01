# Command Discovery

Identify required checks before choosing commands. Include checks defined only in CI, even when the README lists a local test. Reuse current evidence or inspect the relevant workflows and available merge rules. Distinguish required checks from optional jobs. If a requirement cannot be confirmed, report the gap and withhold the affected claim.

To find a command or clarify its scope, consult these sources in order:

1. Repository instructions such as `AGENTS.md`.
2. README and project documentation.
3. Package scripts, build files and task runners.
4. CI workflows.
5. Language defaults only as a fallback.

Stop when the required checks and their scope are clear. Resolve conflicts rather than guessing. If no command exists, use a direct check and explain its limits. In Full mode, record commands in the inline Checks field or the coordinated Validation Commands table.

## Command Evidence

Prefer a project command covering the required behavior. Preserve each result even if a later command succeeds. For noisy output, retain only relevant lines in context and use authorized scratch space for larger logs.

Record the exact command, exit code, output location or inline summary, tested contents and freshness. For skipped checks, state the reason, risk and any substitute. A substitute cannot waive a required check. Apply the [delivery evidence rules](verify-step.md#delivery-evidence).
