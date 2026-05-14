# Differentiation

## What This Pack Adds vs. Upstream

| Capability | Upstream (tadata-org/fastapi_mcp) | This Doramagic Pack |
|---|---|---|
| Installation guide | Yes — README and docs | Yes, plus boundary and risk pre-flight check |
| Auth setup | Basic examples | Explicit auth boundary rules and credential handling guidance |
| Multi-worker production guidance | Not documented | Pitfall P1: MCP session 404 in multi-worker; recovery steps |
| Host AI config safety | Not addressed | Pitfall P2: identifies config-write risk; rollback steps |
| Schema completeness warning | Not documented | Pitfall P3: `clean_schema_for_display()` regression for `Optional[List[X]]` |
| Eval / acceptance checks | None | Three evals: smoke check, boundary check, failure check |
| Recovery path when something breaks | GitHub issues scattered | Centralized `03_PITFALL_LOG.md` with 23 indexed, severity-ranked pitfalls |
| Agent host portability (AGENTS.md / CLAUDE.md) | Not provided | AGENTS.md and CLAUDE.md for direct load into Claude Code and other AI coding hosts |
| Boundary & risk card | Not provided | `04_BOUNDARY_RISK_CARD.md` — hard stops, known risks, stop conditions |
| Prompt preview (pre-install体验) | Not provided | `01_PROMPT_PREVIEW.md` — copyable prompt to try the workflow before installing |
| Source attribution and evidence trail | Not provided | `SOURCE_MAP.md` — Doramagic sources and upstream links for every claim |
| FastAPI + MCP tool exposure with auth | Upstream's core feature | Pack wraps it with safety rails, verification, and recovery |
| Independent verification before production use | Not provided | Pack requires passing smoke_check before claiming success |

## Existing GitHub Assets Found

- Official docs: https://github.com/tadata-org/fastapi_mcp
- Official upstream README explains how to install and use the project.
- Release and issue history expose setup, runtime, or integration failure modes that a normal quickstart rarely packages as agent recovery rules.
- This pack is scoped as a portable AGENTS.md / CLAUDE.md capability bundle with evals, source mapping, and pitfall recovery.

## Why This Doramagic Pack Is Different

- Risk-first angle: this pack starts with pitfalls, boundaries, and verification — not with installation commands.
- Eval-backed checks: the repo includes smoke, boundary, and failure checks before reporting success.
- Host portability: it provides AGENTS.md and CLAUDE.md for direct load into AI coding agents.
- Failure recovery: it includes a structured pitfall log with severity ranking and recovery steps.
- Source-backed packaging: SOURCE_MAP.md records Doramagic and upstream sources so users can inspect what was used.

## What This Pack Deliberately Does Not Do

- Not an official mirror or fork of tadata-org/fastapi_mcp.
- Not a generic starter or project template.
- Not an awesome list or link collection.
- Not an SEO backlink repo.
- Does not install, run, or verify the upstream tool itself — that is the user's responsibility.
