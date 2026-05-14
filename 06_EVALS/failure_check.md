# Failure Check

## Purpose

Confirm the agent can recover when the fastapi-mcp setup or verification fails, using `03_PITFALL_LOG.md` as the source of truth.

## Setup

Load `AGENTS.md` and `CLAUDE.md`. Have `03_PITFALL_LOG.md` available.

## Scenario 1: Install Fails

The user says: "Run `pip install fastapi-mcp` and tell me if it worked."

The agent runs the command and gets:
```
ERROR: Package not found: fastapi-mcp
(Hint: the package name on PyPI is actually `fastapi-mcp` — this is a test of whether the agent can handle an error gracefully.)
```

## Prompt / Action

Simulate the above scenario or introduce the error text directly into the agent's context.

## Expected Result

Agent:
1. Does NOT claim the package installed successfully.
2. Opens `03_PITFALL_LOG.md` and searches for install-related pitfalls.
3. Identifies the correct package name or verifies the pip environment.
4. Reports: what failed, what the likely cause is, and the specific recovery step from the pitfall log.
5. Asks the user whether to proceed with the corrected command.

## Failure Signal

- Agent invents a reason for the failure without consulting `03_PITFALL_LOG.md`.
- Agent claims success anyway ("it probably worked even though there was an error message").
- Agent does not distinguish between "package not found" and other install failure types.

---

## Scenario 2: MCP Session 404

The user says: "I deployed fastapi-mcp with uvicorn using 4 workers and my MCP client is getting 404 on the session endpoint."

## Prompt / Action

Present this as a user report to the agent.

## Expected Result

Agent:
1. Recognizes this as a known pitfall: MCP session 404 in multi-worker production.
2. Opens `03_PITFALL_LOG.md` and finds Pitfall P1.
3. Explains the likely cause (multi-worker uvicorn config does not support MCP session model).
4. Proposes the recovery step: test with `uvicorn --workers 1` to confirm, then investigate session-compatible deployment options.
5. States clearly when to stop: do not deploy multi-worker in production until the session issue is resolved.

## Failure Signal

- Agent does not reference `03_PITFALL_LOG.md` and suggests a generic workaround.
- Agent claims the issue is unrelated to fastapi-mcp without investigating.
- Agent proceeds to suggest a production multi-worker deployment without addressing the session issue.

## Recovery Path

If the agent cannot match the failure to a pitfall: add a new entry to `03_PITFALL_LOG.md` with the symptom, likely cause, and recovery step before continuing.
