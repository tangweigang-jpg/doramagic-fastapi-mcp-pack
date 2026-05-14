# AGENTS.md

## Goal

Use this pack to help an AI coding agent work with `tadata-org/fastapi_mcp` safely and verifiably.

## When To Load This Pack

Load this pack when any of these applies:

- User asks to "expose FastAPI endpoints as MCP tools" or "add MCP to my FastAPI app" and expects the agent to produce a working, boundary-safe setup.
- User asks to "install fastapi-mcp" in any environment without first confirming host compatibility, version, and auth requirements.
- Agent is about to run `pip install fastapi-mcp` or invoke any upstream command that modifies the host AI configuration (MCP host, Claude, Cursor).
- Agent needs to verify that an fastapi-mcp integration actually works before reporting success.
- Agent encounters an error during fastapi-mcp setup or runtime and needs a structured recovery path.
- User wants the agent to handle auth, permission boundaries, or credential management in an FastAPI-to-MCP workflow.

Do NOT load this pack for generic Python, FastAPI, or API questions unrelated to MCP tool exposure.

## Inputs Expected From User

- Target host or coding environment (Claude Code, Cursor, generic MCP host).
- Task goal (e.g., "expose my /items and /orders endpoints as MCP tools with auth").
- Safety boundary (what may or may not be accessed or modified).
- Whether external tools, browser, network, filesystem, or credentials are allowed.

## Allowed Actions

- Read files in this pack.
- Ask clarifying questions before using external tools, network, filesystem, or credentials.
- Produce a plan and run only user-approved verification commands.
- Run evals from `06_EVALS/` to verify behavior.
- Record failures in the pitfall log format.

## Disallowed Actions

- Do not claim official endorsement by tadata-org/fastapi_mcp.
- Do not access secrets or credentials without explicit user approval.
- Do not send messages, publish, purchase, delete, or modify external systems without explicit user approval.
- Do not claim the upstream tool is installed or working until an acceptance check passes.
- Do not expose endpoints beyond the explicitly approved boundary set.

## How To Use (Step-by-Step)

1. **Load the pack**: Read `AGENTS.md` and `CLAUDE.md` into your context.
2. **Restate the task**: Confirm what the user wants to achieve in concrete terms.
3. **Check boundaries**: Read `04_BOUNDARY_RISK_CARD.md` before taking any action that touches external tools, network, filesystem, or credentials.
4. **Verify host compatibility**: Confirm the target host (Claude Code, Cursor, MCP client) is compatible with fastapi-mcp before installation.
5. **Run the smoke check**: Use `06_EVALS/smoke_check.md` to confirm the agent understands the task and boundaries.
6. **Install and verify**: If the smoke check passes, proceed with installation in an isolated environment.
7. **Handle failures**: If any step fails, consult `03_PITFALL_LOG.md` for the specific recovery path. Do not continue past a failure without a recovery plan.
8. **Report with evidence**: When done, report what was verified and what remains unverified.

## Failure Recovery Table

| Failure symptom | Likely cause | Recovery step |
|---|---|---|
| `ModuleNotFoundError: fastapi-mcp` after install | Wrong Python environment or version | Verify `pip show fastapi-mcp` in the target env; check Python path |
| MCP session 404 in production | Multi-worker config issue (Pitfall #1) | Stop. Do not proceed. Check https://github.com/tadata-org/fastapi_mcp/issues/189 |
| Auth/permission error on endpoint exposure | Missing or misconfigured auth layer | Review `04_BOUNDARY_RISK_CARD.md`; confirm user approved credential access |
| Agent claims success without evidence | Premature success claim | Re-run `06_EVALS/smoke_check.md`; require concrete evidence before reporting success |
| Host AI config modified unexpectedly | Tool writes to MCP host config | Stop. Identify which config files were modified; provide rollback steps |
| OpenAPI-to-MCP conversion drops optional params | Schema cleaning regression (Pitfall #7) | Check https://github.com/tadata-org/fastapi_mcp/issues/304; avoid v0.3.4 if affected |
| Version compatibility confusion | Mixed release notes | Pin to a specific verified version; consult `03_PITFALL_LOG.md` release notes |

## Verification Steps

1. Read `00_QUICK_START.md` and `04_BOUNDARY_RISK_CARD.md`.
2. Run at least one eval in `06_EVALS/` (start with `smoke_check.md`).
3. Check `03_PITFALL_LOG.md` before escalating a failure.
4. Do not claim success without a passing eval and documented evidence.

## Source / Risk Reminder

This is an independent Doramagic pack. Use `SOURCE_MAP.md` for evidence and source links.
