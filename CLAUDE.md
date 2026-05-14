# CLAUDE.md

This file supplements `AGENTS.md` with Claude Code-specific runtime instructions.

## Loading This Pack

Before starting work on any fastapi-mcp task, run:

```
/read AGENTS.md
/read 04_BOUNDARY_RISK_CARD.md
```

This ensures the agent has boundary rules and recovery paths in context before taking any action.

## Per-Task Workflow

### 1. Task Intake

When the user asks to work with fastapi-mcp, FastAPI MCP exposure, or MCP tool generation from a FastAPI app:

1. State what you understood the goal to be.
2. Ask whether browser, network, filesystem, or credential access is approved for this task.
3. If the task involves installing, configuring, or invoking fastapi-mcp, load `00_QUICK_START.md` and confirm the install command and environment.

### 2. Boundary Check (Mandatory Before External Actions)

Before calling `pip install`, running any FastAPI app, accessing credentials, or modifying host config, explicitly state:

- Which boundary from `04_BOUNDARY_RISK_CARD.md` applies.
- What the user has approved vs. what requires new approval.
- Whether the target environment is isolated (recommended for first use).

### 3. Verification First

Do not claim the tool works until:

1. `06_EVALS/smoke_check.md` has been run (or its equivalent reasoning applied).
2. Any install command produced the expected output.
3. The agent can point to specific evidence (output, file, or eval result), not just assumptions.

### 4. If Blocked or Failed

Stop. Do not continue past a failure with a generic workaround.

1. Open `03_PITFALL_LOG.md` and find the matching entry.
2. Apply the recovery step listed there.
3. If no entry matches, add a new pitfall entry with: symptom, likely cause, recovery step, and source link.
4. Report to the user: what failed, what the recovery step is, and whether to proceed.

### 5. Success Reporting

When the task is complete, report:

- What was verified (eval passed, install succeeded, endpoint exposed).
- What remains unverified (auth in production, multi-worker config).
- Any open pitfalls or boundary risks that require human decision.

## Claude Code Tool Usage Rules

- Use `ls`, `grep`, `read` freely for exploration.
- Use `bash` only for commands the user has explicitly approved.
- Ask before running `pip install`, `python -m fastapi_mcp`, or any command that modifies the filesystem outside the project directory.
- Never run destructive commands (`rm -rf`, `git push --force`, etc.) without asking.
- Keep all tool calls explicit in the transcript — do not silently skip or combine risky operations.

## Quick Reference

| File | When to open |
|---|---|
| `00_QUICK_START.md` | Before running any install command |
| `04_BOUNDARY_RISK_CARD.md` | Before any network, filesystem, or credential action |
| `06_EVALS/smoke_check.md` | After intake, before claiming success |
| `03_PITFALL_LOG.md` | When any step fails or is unclear |
| `SOURCE_MAP.md` | When user asks where information came from |
