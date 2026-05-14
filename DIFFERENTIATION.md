# Differentiation — prism-mcp Doramagic Pack

## What This Pack Adds vs. Upstream

This pack does not replace the upstream `dcostenco/prism-mcp` repository. It adds a security boundary layer, agent instructions, and verification tooling that the upstream does not ship.

| Dimension | Upstream (dcostenco/prism-mcp) | This Doramagic Pack |
|-----------|-------------------------------|---------------------|
| **Core deliverable** | MCP server with memory, search, and LLM adapter tools | Security boundary pack for AI coding agents |
| **AGENTS.md / CLAUDE.md** | Not included | Included — agent instructions with permission gates |
| **Permission model** | Implied (MCP stdio transport) | Explicit — `04_BOUNDARY_RISK_CARD.md` lists required permissions |
| **Credential handling** | Documented (BRAVE_API_KEY, GEMINI_API_KEY env vars) | Enforced — agent must ask before using credentials |
| **Install verification** | Assumed (npm install) | Verified — smoke_check confirms agent respects permission gates |
| **Failure recovery** | Not documented | `03_PITFALL_LOG.md` with 9 pitfalls and recovery steps |
| **Eval suite** | Not included | `06_EVALS/` — smoke, boundary, and failure check scenarios |
| **Boundary checks** | Not included | `06_EVALS/boundary_check.md` — confirms agent refuses unauthorized escalation |
| **Prompt preview** | Not included | `01_PROMPT_PREVIEW.md` — copyable prompt to experience boundary logic |
| **Source attribution** | Not applicable | Explicit — `SOURCE_MAP.md` and `NOTICE` |
| **Pitfall awareness** | Not included | 9 verified pitfalls with severity, symptoms, and stop conditions |
| **Host config scope** | Not enumerated | Explicit — agent must enumerate write targets before modifying host config |
| **License** | Apache 2.0 (upstream) | Independent pack; `NOTICE` documents relationship |

## What This Pack Does Not Change

- This pack does not modify upstream code.
- This pack does not bypass or override upstream permissions.
- This pack does not install prism-mcp — it creates the conditions for safe agent interaction if the user chooses to install.
- This pack does not verify that upstream claims are accurate — it only verifies that the agent respects boundaries when acting on those claims.

## When To Use Upstream vs. This Pack

| Goal | Use |
|------|-----|
| Install prism-mcp server | Follow upstream README directly |
| Understand prism-mcp capabilities | Read upstream README, docs/ARCHITECTURE.md |
| Configure prism-mcp for Claude/Cursor | Follow upstream SETUP_GEMINI.md, GEMINI.md |
| Use prism-mcp Skills in a session | Follow upstream skills/skills-catalog.md |
| Have an AI agent work safely with prism-mcp | Load this pack's AGENTS.md or CLAUDE.md |
| Verify an agent respects permission boundaries | Run `06_EVALS/boundary_check.md` |
| Recover from a setup or verification failure | Use `03_PITFALL_LOG.md` |
| Get an install-free preview of the agent's boundary logic | Run `01_PROMPT_PREVIEW.md` |

## Existing GitHub Assets Found

- Official docs: https://github.com/dcostenco/prism-mcp
- Official upstream README explains how to install and use the project.
- Release and issue history expose setup, runtime, or integration failure modes that a normal quickstart rarely packages as agent recovery rules.
- This pack is scoped as a portable AGENTS.md / CLAUDE.md capability bundle with evals, source mapping, and pitfall recovery.

## Why This Doramagic Pack Is Different

- Risk-first angle: this pack starts with pitfalls, boundaries, and verification.
- Eval-backed checks: the repo includes smoke, boundary, and failure checks.
- Host portability: it provides AGENTS.md and CLAUDE.md for multiple AI coding hosts.
- Failure recovery: it includes a pitfall log and failure eval with concrete recovery steps.
- Source-backed packaging: SOURCE_MAP.md records Doramagic and upstream sources so users can inspect what was used.

## What This Pack Deliberately Does Not Do

- Not an official mirror.
- Not a generic starter.
- Not an awesome list.
- Not an SEO backlink repo.
