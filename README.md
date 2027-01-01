# swe-workflow

A lightweight, structured Software Engineering Workflow (SWE workflow) for AI coding agents. It targets the portable Agent Skills core and is designed for **Pi**, **Claude Code**, **Cursor**, **Codex**, and **Gemini**; discovery paths and host-specific behavior vary by version.

> Every code task starts with workflow triage. Bounded work stays lightweight; risky or coordination-heavy implementation uses a persisted plan.

## What It Does

Use evidence to choose the next action. Resolve a material unknown, advance the authorized change, satisfy a requirement or save state needed for the next step. If an action does none of these, skip it.

The phases are checkpoints, not a fixed sequence of tool calls. Load detailed guidance only when needed. An existing result can satisfy a check, but it cannot authorize an edit or replace final review.

Full mode always requires plan approval, one authorized writer and final review. The layout depends on coordination, not the number of checks:

- **One bounded outcome:** use a [single plan](references/compact-plan.md) with an inline step. A package repair, its consumer checks and its review notes can share one scope.
- **Dependent outcomes, staged rollout or durable handoff:** use [separate steps](references/create-plan.md). For example, ship a compatible package before migrating downstream callers.

Both use `plans/<YYYY-MM-DD>-<slug>/plan.md`. Only coordinated plans add `steps/step-N.md`. Resume existing plans in their original format. A session snapshot in `plans/context.md` is not edit authorization.

## Why

A passing test suite can miss a broken package or a rule copied into two callers. The workflow asks the agent to show what it tested, what still works and what remains unverified. See the [benchmark results](#benchmark-results) for measured trade-offs and [`SKILL.md`](SKILL.md) for the agent instructions.

## Expected Agent Behavior

For clear localized work and read-only review/discovery, the agent starts with:

```text
Workflow mode: Lightweight — <reason>; success: <outcome>; plan: no.
```

For risky, coupled, cross-session, contract-changing, or still-materially-ambiguous implementation, it starts with:

```text
Workflow mode: Full
Reason: ...
Success criteria:
- ...
Plan needed: yes
```

File count alone does not select Full. Lightweight discovery escalates before target-file edits when it uncovers Full-mode risk. In Full mode, valid plans record `Open Questions` as `None.`, surface decision-sensitive choices, and require exactly one writer step marked `IN_PROGRESS` before implementation.

## Clear Communication and Implementation Quality

Agents use STE-inspired writing for all agent-authored prose. This includes answers, handoffs, plans, reports, documentation, comments, and docstrings. Agents use short, direct sentences. They use one main idea per sentence. They use consistent terms and unambiguous references. Technical terms, identifiers, code, commands, paths, quotations, generated content, third-party content, and exact formats keep their meaning. The skill does not claim formal ASD-STE100 compliance.

After triage, agents lead with the answer or outcome. They retain material evidence, validation, uncertainty, caveats, and residual risks. Headings, lists, tables, and evidence labels are optional tools, not a required response shape. An exact JSON or other machine-readable contract takes precedence over added prose when its schema permits no extra text.

Implementation quality remains separate from writing quality. Agents inspect local patterns and existing implementations before changing logic. They prefer the smallest complete change, avoid duplicate business rules and speculative abstractions, identify the regression surface of shared changes, and validate requested and preserved behavior. DRY is not permission for premature abstraction or unrelated cleanup.

## Installation

Via the [Agent Skills CLI](https://skills.sh):

```bash
# Install globally (all supported agents)
npx skills add ex-git/swe-workflow -g

# Install for a specific agent
npx skills add ex-git/swe-workflow -g --agent claude
npx skills add ex-git/swe-workflow -g --agent cursor
npx skills add ex-git/swe-workflow -g --agent pi
npx skills add ex-git/swe-workflow -g --agent codex
npx skills add ex-git/swe-workflow -g --agent gemini
```

### Manual install

Copy the skill directory to your host's documented skill location. Common locations are shown below; verify them against the current host version:

```bash
# Pi
cp -r swe-workflow ~/.pi/agent/skills/

# Claude Code
cp -r swe-workflow ~/.claude/skills/

# Cursor
cp -r swe-workflow ~/.cursor/skills/

# Codex
cp -r swe-workflow ~/.codex/skills/

# Gemini
cp -r swe-workflow ~/.gemini/skills/
```

## Structure

```
swe-workflow/
├── SKILL.md                     # Agent-facing entry point (mandatory router/contract)
├── references/                  # Guidance loaded as needed
│   ├── compact-plan.md           # Bounded Full template and status rules
│   ├── task-overview-template.md # Coordinated overview template
│   ├── step-template.md         # Coordinated step template
│   ├── code-quality.md          # Reusable code quality bar
│   ├── delegated-guards.md      # Standalone guards for child agents in multi-agent setups
│   ├── checkpoint.md            # Reflect on changes + dump context before pause
│   ├── command-discovery.md      # Validation command discovery
│   ├── risk-classification.md    # Compact risk routing rules
│   ├── project-agents-template.md # Template for target repo AGENTS.md
│   ├── require-clarification.md
│   ├── create-plan.md
│   ├── resume-workflow.md
│   ├── execute-step.md
│   ├── verify-step.md           # Evidence, step completion and final review
│   ├── persist-plan.md
│   └── global-reflection.md
├── examples/                    # Worked examples and behavioral evaluation cases
│   ├── pr-review-addendum.md    # Optional evidence for individual PRs
│   ├── evaluation-prompts.md    # Expected/forbidden behavior matrix
│   └── plan-example.md          # Current vertical-slice plan example
├── scripts/
│   └── validate.mjs             # Metadata/link/contract regression checks
├── AGENTS.md                    # Repo-level agent instructions / template
├── CHANGELOG.md
├── LICENSE
├── package.json
└── README.md
```

## Production Code Quality Setup

This skill provides the workflow contract. For production codebases, pair it with a project-level `AGENTS.md`.

Recommended setup:

1. Install `swe-workflow`.
2. Copy [`references/project-agents-template.md`](references/project-agents-template.md) into the target repo as `AGENTS.md`.
3. Fill in required commands, architecture rules, API rules, data rules, security rules, testing rules, and do-not-touch areas.
4. Test the setup with [`examples/evaluation-prompts.md`](examples/evaluation-prompts.md).

Keep `SKILL.md` small. Put project-specific rules in the target repo's `AGENTS.md`, not in this skill.

## Execution efficiency

Group independent reads and checks when the available tools support it. Otherwise work sequentially. For example, read a parser and its tests together, but wait for a successful build before testing its output. An existing project command or short script can handle predictable steps if it preserves each result.

If only the PR text changed, review it against the recorded result for the unchanged package. If a runtime dependency changed, refresh the affected proof. If the next step migrates a client, verify the client separately against that package after the handoff and writer transition.

## Delivery evidence

Both modes use the [final review](references/verify-step.md#final-review). Check the actual deliverable, not just a proxy. A passing source test cannot establish that an installed package works. For material risk or an explicit user or project requirement, reuse matching independent CI or obtain a fresh independent check. Your own tests cannot replace it. Report missing proof instead of declaring completion.

For requested PR drafts, put observed results and limitations in the existing sections. The [optional addendum](examples/pr-review-addendum.md) supplements a description, not the repository template. The skill does not enforce CI or authorize publishing.

## Benchmark results

Two small pilots used hosted GPT-6 Luna and GPT-6.2 Sol. They tested an earlier evidence-driven candidate (package SHA-256 prefix `dd0e6f98`), **not v1.15.0**. Each model ran each task twice per setup.

### With and without the skill

In a 24-session booking and pricing study, we changed one business rule at a single site and checked every affected caller. We also introduced two faults in one caller, one at a time, to see whether the new tests caught both.

| Result | No skill | Earlier candidate | Experimental guidance |
|---|---:|---:|---:|
| Working code and passing local tests | 8/8 | 8/8 | 7/8 |
| Independent smoke check passed on final code | 8/8 | 8/8 | 7/8 |
| One rule edit reached all applicable callers | 6/8 | 6/8 | 6/8 |
| Tests caught both faults | 3/8 | 4/8 | 5/8 |
| Both maintenance checks passed on the same change | 3/8 | 4/8 | 4/8 |
| Mean seconds to final reply | 47.78 | 79.17 | 90.36 |
| Output tokens across eight sessions | 15,009 | 25,033 | 28,363 |

On these tasks, the skill took longer without a consistent quality gain. Times include scripted approvals for the skill groups and one experimental run that stopped before delivery. Extra guidance on shared rules missed the 7/8 combined target: Sol passed 4/4 and Luna 0/4.

### What targeted feedback changed

All 32 sessions used the earlier candidate on JavaScript and Python permission and shipping tasks. All implementations passed the behavior and independent smoke checks. The difference was in the regression tests.

- **Smoke results only:** 16 suites caught 81 of 96 injected faults. Mean time was 79.51 seconds.
- **Smoke results plus optional advice:** 16 suites caught 82 faults before advice and 89 afterward. Mean time was 80.21 seconds. Luna improved from 34/48 to 41/48. Sol already caught 48/48.

All seven gains were in the categories named by the advice. The study did not test whether a general reminder would work as well. The project-specific check is not part of the skill.

## Verification

Validate the packaged skill contract:

```bash
npm test
npm pack --dry-run
```

Repository validation requires Node.js 18+ and Ruby's standard YAML library (used for full front-matter parsing). `npm test` checks front matter and field types, version alignment, unsupported aliases, internal links, packaged paths, required template fields, Git-safety rules, nested-plan discovery, lifecycle ownership, two-mode routing, writing contracts, adaptive response guidance, implementation-quality markers, and evaluation coverage.

For behavioral evaluation, run the expected/forbidden cases in [`examples/evaluation-prompts.md`](examples/evaluation-prompts.md) and record the host/model version. The matrix checks clear and complete output, exact machine-readable responses, reuse, regression protection, and restraint against over-engineering. It does not use word-count limits as a quality proxy. A useful vague-request smoke test is:

```text
Add email validation.
```

Expected: start with Lightweight discovery, inspect the existing contract, ask only unresolved decision-critical questions, and escalate to Full before edits only when the resulting implementation meets Full criteria.

## Multi-Agent Handoffs

The task plan and context files are portable across agents. Agent A can complete steps 1–3 and dump context; Agent B reads `plans/context.md` if present, scans `plans/<YYYY-MM-DD>-<slug>/plan.md` and step statuses to find active work, verifies relevant entries in the current workspace, and picks up at step 4.

## Subagent / Multi-Agent Orchestration

This skill supports both **orchestrator** and **delegated child** roles:

| Role | What applies | What's skipped |
|------|-------------|----------------|
| **Orchestrator** (top-level agent, user-facing) | Selects Lightweight or Full; owns escalation, planning, and final verification | Nothing |
| **Delegated child** (focused task from another agent) | Behavioral Guards + Code Quality Bar | Triage block, plan creation, pre-edit gate |

### How it works

When an agent receives a focused task from an orchestrator (not an open-ended user request) with explicit scope and success criteria, it automatically enters **Delegated Mode** — defined in `SKILL.md`. No platform-specific hooks needed; the LLM self-detects based on its context.

### For orchestrator authors

Three options for child agents, from lightest to heaviest:

1. **Inject only `references/delegated-guards.md`** — minimal overhead, standalone file with behavioral guards and code quality bar. Works on any platform that supports injecting text into a child's context.
2. **Inject the full skill** — children self-detect Delegated Mode and skip the ceremony. More tokens but requires no orchestrator-side configuration.
3. **No skill injection** — rely on the orchestrator's task prompt to encode quality expectations. Least overhead, most fragile.

### Platform examples

```bash
# Pi: configure child context to inherit the skill, or inject only the guards file
# Confirm inheritance behavior against the installed orchestration extension/version

# Claude Code: reference in child context
# Cursor: include in child rules
# Codex: include in child system instructions
# Any LLM: paste references/delegated-guards.md into child context
```

## Documentation

- [`SKILL.md`](SKILL.md) — the full agent-facing workflow
- [`CHANGELOG.md`](CHANGELOG.md) — release history
- [`examples/`](examples) — worked example plans

## License

MIT — see [LICENSE](LICENSE).
