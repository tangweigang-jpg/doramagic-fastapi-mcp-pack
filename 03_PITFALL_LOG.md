# Pitfall Log

## Top 3 Actionable Pitfalls

These three require action before proceeding. Stop and verify before continuing.

---

### P1 · MCP Session 404 in Multi-Worker Production

- **Severity**: High / blocking
- **Symptom**: MCP client cannot establish a session; returns 404 on session endpoints.
- **Likely cause**: Multi-worker uvicorn/gunicorn config does not support MCP's session model.
- **Recovery**: Stop. Do not deploy to production with multiple workers until verified. Test with a single worker first.
- **Verify**: `uvicorn --workers 1` resolves the 404? If yes, the multi-worker path needs further investigation.
- **Source**: [GitHub issue #189](https://github.com/tadata-org/fastapi_mcp/issues/189) — still open as of this pack version.
- **When to stop**: Always stop on session 404 in any production-adjacent environment.

---

### P2 · Host AI Config Modification on Install

- **Severity**: Medium / blocking in unknown environments
- **Symptom**: `pip install fastapi-mcp` silently writes to MCP host config, Claude config, or Cursor config directory.
- **Likely cause**: Install script or post-install hook writes to `~/.claude/` or similar host config paths.
- **Recovery**: Identify which files were modified. Provide a rollback command before continuing. Do not proceed with unknown config changes.
- **Verify**: Run install in an isolated virtual environment; compare `~/.claude/` and `~/.config/` before and after.
- **Source**: `capability.host_targets` on the upstream repo — targets include `mcp_host`, `claude`, `cursor`.
- **When to stop**: When install is run outside a clean/isolated environment without confirmed rollback path.

---

### P3 · OpenAPI Schema Loses Optional[List[X]] Parameters

- **Severity**: Medium
- **Symptom**: `clean_schema_for_display()` strips `anyOf` and loses `Optional[List[X]]` parameter definitions; downstream tools receive incomplete schemas.
- **Likely cause**: Schema cleaning logic has a regression affecting list-of-optional parameter handling.
- **Recovery**: Pin to a version before the regression (check release notes for when it was introduced). Avoid auto-generated schemas for complex optional params.
- **Verify**: Define an endpoint with `Optional[List[str]]` query param; expose via MCP; inspect the tool schema received by the MCP client.
- **Source**: [GitHub issue #304](https://github.com/tadata-org/fastapi_mcp/issues/304) — still open as of this pack version.
- **When to stop**: When schema completeness is a requirement and the target version is affected.

---

## Navigable Pitfall Index

| # | Category | Title | Severity | Status |
|---|---|---|---|---|
| 4 | Install | v0.1.8 release notes | Medium | Verify fixed in later release |
| 5 | Install | v0.2.0 release notes | Medium | Verify fixed in later release |
| 6 | Install | v0.3.4 release notes | Medium | Verify fixed in later release |
| 7 | Config | clean_schema_for_display() strips anyOf | Medium | **See P3 above** |
| 8 | Config | v0.3.6 release notes | Medium | Verify fixed in later release |
| 9 | Config | MCPWatch observability suggestion | Medium | Open issue; verify relevance |
| 10 | Config | Host AI config modification on install | Medium | **See P2 above** |
| 11 | Capability | Assumptions not validated in docs | Medium | Requires downstream verification |
| 12 | Maintenance | v0.3.0 release notes | Medium | Verify fixed in later release |
| 13 | Maintenance | v0.3.3 OpenAPI conversion regression fix | Medium | Fixed in v0.3.3 |
| 14 | Maintenance | v0.4.0 release notes | Medium | Verify fixed in later release |
| 15 | Maintenance | Description passed as version (bug) | Medium | Open issue; verify still present |
| 16 | Maintenance | Maintainer activity signals unknown | Medium | Check recent commits/PRs |
| 17 | Security | v0.3.1 Authorization release | Medium | Verify auth behavior in target version |
| 18 | Security | v0.3.2 release notes | Medium | Verify fixed in later release |
| 19 | Security | v0.3.7 release notes | Medium | Verify fixed in later release |
| 20 | Security | No sandbox install executed yet | Medium | Requires first-party verification |
| 21 | Security | Scoring risk flagged (no demo) | Medium | Downstream review required |
| 22 | Maintenance | Issue/PR response quality unknown | Low | Sample recent issues |
| 23 | Maintenance | Release recency unknown | Low | Check last release date |

---

## Full Pitfall Entries

### 4 · Install · v0.1.8

- **Severity**: Medium
- **Evidence**: [Release v0.1.8](https://github.com/tadata-org/fastapi_mcp/releases/tag/v0.1.8)
- **Impact**: May increase first-time trial or production onboarding cost.
- **Recovery**: Check if the issue documented in v0.1.8 is resolved in a later version before using it.

### 5 · Install · v0.2.0

- **Severity**: Medium
- **Evidence**: [Release v0.2.0](https://github.com/tadata-org/fastapi_mcp/releases/tag/v0.2.0)
- **Impact**: May affect upgrade, migration, or version selection decisions.
- **Recovery**: Check release notes for breaking changes; verify against your target version.

### 6 · Install · v0.3.4

- **Severity**: Medium
- **Evidence**: [Release v0.3.4](https://github.com/tadata-org/fastapi_mcp/releases/tag/v0.3.4)
- **Impact**: May affect upgrade, migration, or version selection decisions.
- **Recovery**: If using v0.3.4, verify the noted issue is not affecting your use case.

### 7 · Config · clean_schema_for_display() — **see P3 above**

### 8 · Config · v0.3.6

- **Severity**: Medium
- **Evidence**: [Release v0.3.6](https://github.com/tadata-org/fastapi_mcp/releases/tag/v0.3.6)
- **Impact**: May increase first-time trial or production onboarding cost.
- **Recovery**: Verify the issue in v0.3.6 is resolved in a later version.

### 9 · Config · MCPWatch Observability Example

- **Severity**: Medium
- **Evidence**: [Issue #303](https://github.com/tadata-org/fastapi_mcp/issues/303) — still open
- **Impact**: Production observability path is not documented; users must build their own.
- **Recovery**: If observability is required, evaluate MCPWatch separately and do not assume it is integrated.

### 10 · Config · Host AI Config Modification — **see P2 above**

### 11 · Capability · Assumptions Not Backed by Evidence

- **Severity**: Medium
- **Evidence**: `capability.assumptions` on upstream repo — README/docs assumed current for first validation pass.
- **Impact**: If assumptions are wrong, promised capability will not materialize.
- **Recovery**: Treat every stated capability as a hypothesis; verify via `06_EVALS/` before reporting as fact.

### 12 · Maintenance · v0.3.0

- **Severity**: Medium
- **Evidence**: [Release v0.3.0](https://github.com/tadata-org/fastapi_mcp/releases/tag/v0.3.0)
- **Impact**: May affect upgrade, migration, or version selection.
- **Recovery**: Verify which issues v0.3.0 introduced or resolved before selecting this version.

### 13 · Maintenance · v0.3.3 OpenAPI Conversion Regression

- **Severity**: Medium
- **Evidence**: [Release v0.3.3](https://github.com/tadata-org/fastapi_mcp/releases/tag/v0.3.3) — "Fix OpenAPI Conversion Regression"
- **Impact**: If upgrading from pre-v0.3.3, OpenAPI conversion behavior may have changed.
- **Recovery**: Pin and test if OpenAPI conversion accuracy is critical. v0.3.3 is the fix version.

### 14 · Maintenance · v0.4.0

- **Severity**: Medium
- **Evidence**: [Release v0.4.0](https://github.com/tadata-org/fastapi_mcp/releases/tag/v0.4.0)
- **Impact**: May affect upgrade decisions.
- **Recovery**: Check v0.4.0 release notes for breaking changes.

### 15 · Maintenance · Description Passed as Version (Bug)

- **Severity**: Medium
- **Evidence**: [Issue #293](https://github.com/tadata-org/fastapi_mcp/issues/293) — still open
- **Impact**: MCP server may report incorrect version, complicating diagnostics.
- **Recovery**: When debugging version-related issues, verify the actual installed version via `pip show fastapi-mcp` rather than server-reported metadata.

### 16 · Maintenance · Maintainer Activity Unknown

- **Severity**: Medium
- **Evidence**: `last_activity_observed` not recorded on upstream repo.
- **Impact**: Hard to gauge project health or support likelihood.
- **Recovery**: Check recent commit history and issue response latency yourself before relying on the project for critical integrations.

### 17 · Security · v0.3.1 Authorization

- **Severity**: Medium
- **Evidence**: [Release v0.3.1](https://github.com/tadata-org/fastapi_mcp/releases/tag/v0.3.1) — "Authorization"
- **Impact**: Authorization behavior may have changed; verify your auth setup against the new behavior.
- **Recovery**: If using auth, test authorization decisions carefully after upgrading to or past v0.3.1.

### 18 · Security · v0.3.2

- **Severity**: Medium
- **Evidence**: [Release v0.3.2](https://github.com/tadata-org/fastapi_mcp/releases/tag/v0.3.2)
- **Impact**: Security-relevant release; verify changes before upgrading.
- **Recovery**: Review v0.3.2 release notes for security implications.

### 19 · Security · v0.3.7

- **Severity**: Medium
- **Evidence**: [Release v0.3.7](https://github.com/tadata-org/fastapi_mcp/releases/tag/v0.3.7)
- **Impact**: Security-relevant release; verify changes before upgrading.
- **Recovery**: Review v0.3.7 release notes for security implications.

### 20 · Security · No Sandbox Install Executed

- **Severity**: Medium
- **Evidence**: `risks.safety_notes` — no sandbox install completed by pack author.
- **Impact**: Downstream verification is required before production use.
- **Recovery**: Run your own isolated install in a sandbox before using in any sensitive environment.

### 21 · Security · Scoring Risk (No Demo)

- **Severity**: Medium
- **Evidence**: `risks.scoring_risks` — no demo available for evaluation.
- **Impact**: Risk score cannot be fully validated without a live demo.
- **Recovery**: Request a demo or test in isolation before production deployment.

### 22 · Maintenance · Issue/PR Response Quality Unknown

- **Severity**: Low
- **Evidence**: `issue_or_pr_quality=unknown` on upstream.
- **Impact**: Hard to predict whether issues will get maintainer attention.
- **Recovery**: Sample 3-5 recent issues to gauge response time and quality before relying on community support.

### 23 · Maintenance · Release Recency Unknown

- **Severity**: Low
- **Evidence**: `release_recency=unknown` on upstream.
- **Impact**: Documentation may lag behind the actual code.
- **Recovery**: Compare the latest release date against the README install commands; update commands if they reference outdated versions.
