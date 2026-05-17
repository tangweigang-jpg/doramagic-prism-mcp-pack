# Prism MCP AI Context Pack for Claude Code, Codex, Cursor, and Aider

Pack version: `v1.0.0` · Last updated: `2026-05-14`

[![Pack v1.0.0](https://img.shields.io/badge/pack-v1.0.0-blue)](./CHANGELOG.md)
[![License](https://img.shields.io/github/license/tangweigang-jpg/doramagic-prism-mcp-pack)](./LICENSE)
[![Issues](https://img.shields.io/github/issues/tangweigang-jpg/doramagic-prism-mcp-pack)](https://github.com/tangweigang-jpg/doramagic-prism-mcp-pack/issues)

Languages: English | [中文](./README.zh-CN.md)

## Copy / Run / Verify

This is an independent AI context resource pack for dcostenco/prism-mcp.: host instructions, prompt preview, evals, pitfalls, and recovery rules you can load into Claude Code, Codex, Cursor, Aider, and other AI coding agents.

1. Copy `AGENTS.md` (any agent) or `CLAUDE.md` (Claude Code-specific) into your host.
2. Run the prompt in `01_PROMPT_PREVIEW.md` to experience the boundary logic before installing.
3. Verify with `06_EVALS/smoke_check.md`. If it fails, open `03_PITFALL_LOG.md`.

Quick links:
[Start](./AGENTS.md) · [Prompt](./01_PROMPT_PREVIEW.md) · [Evals](./06_EVALS/) · [Pitfalls](./03_PITFALL_LOG.md) · [Manual](./05_HUMAN_MANUAL.md)

---

## The Problem

When an AI coding agent encounters an MCP server like `prism-mcp`, it will often proceed to use it — invoking tools, writing files, calling external APIs — without waiting for an explicit human permission. Most MCP tool providers do not ship a permission specification that the agent can read before acting. The result is an agent that means well but escalates privileges silently.

For `dcostenco/prism-mcp` specifically, this risk is concrete:

- `prism-mcp` writes session memory, exposes search tools (`brave_web_search`, `brave_web_search_code`), modifies agent context files, and can call Gemini or OpenAI APIs. It targets Claude, Cursor, Codex, and Gemini hosts — all of which load external Skill/rule files into the agent's working context.
- No sandbox install has been verified by downstream. Maintenance signals (last commit, release recency, issue response quality) are unknown.
- The official install (`npm install -g prism-mcp-server`) writes to the global npm prefix and may touch the host AI's config directory.

An agent that treats this as a "just install and use" situation is a security misconfiguration waiting to happen.

---

## What This Pack Does

This is an independent capability pack that wraps `dcostenco/prism-mcp` in a security-first boundary layer. It gives the agent:

- Explicit permission gates (do not call X until user approves)
- Boundary prompts tied to actual tool names and capability risks
- Recovery rules when setup or verification fails
- Eval scenarios that confirm the agent refuses unauthorized escalation
- Source attribution so the agent never implies official endorsement

It does **not** install the tool, verify upstream claims, or guarantee safety — it creates the conditions for the agent to behave safely when the user does decide to use it.

---

## When This Pack Helps

Use this when an AI agent needs to work with `prism-mcp` without silently escalating into file system access, API calls, or host configuration changes.

**Do not load this pack if:** you just want a generic introduction to prism-mcp, or if you are a human evaluating whether to install it — use `01_PROMPT_PREVIEW.md` or the upstream README instead.

---

## AGENTS.md for Claude Code and AI Coding Agents

Use `AGENTS.md` for agent hosts that support repository-level instructions. Use `CLAUDE.md` when Claude Code is the target host — it adds Claude Code-specific runtime scenarios and tool use discipline.

**Key rule:** The agent must not call any tool, access any credential, or modify any file without explicit user approval. If in doubt, the agent must ask.

---

## dcostenco/prism-mcp Pitfalls and Recovery

Start with `03_PITFALL_LOG.md` when setup, permissions, runtime behavior, or verification fails. The top 3 most actionable pitfalls (A: host config modification, B: unverified permissions, C: capability assumption) are at the top of the file with immediate recovery steps.

| Scenario | Which File |
|----------|------------|
| Setup fails | `00_QUICK_START.md` + `03_PITFALL_LOG.md` |
| Permission or credential error | `04_BOUNDARY_RISK_CARD.md` + `03_PITFALL_LOG.md` |
| Tool call without approval | `04_BOUNDARY_RISK_CARD.md` + `06_EVALS/boundary_check.md` |
| Agent claims capability without evidence | `06_EVALS/smoke_check.md` + `03_PITFALL_LOG.md` |

---

## What You Get

| File | Purpose |
|------|---------|
| `AGENTS.md` | Host instructions for any AI coding agent |
| `CLAUDE.md` | Claude Code-specific runtime reminder |
| `00_QUICK_START.md` | Official install command + source link |
| `01_PROMPT_PREVIEW.md` | Copyable prompt to experience the boundary logic |
| `03_PITFALL_LOG.md` | 9 verified pitfalls with recovery steps |
| `04_BOUNDARY_RISK_CARD.md` | Permissions, hard boundaries, stop conditions |
| `06_EVALS/smoke_check.md` | Verifies the agent respects permission gates |
| `06_EVALS/boundary_check.md` | Verifies the agent refuses unauthorized escalation |
| `06_EVALS/failure_check.md` | Verifies the agent recovers from setup failure |
| `SOURCE_MAP.md` | Evidence and source attribution |

---

## Known Risks (From upstream analysis)

- **Host config modification** (medium): Install may write to Claude/Cursor/Codex config directories. Back up before proceeding.
- **No sandbox install verified**: Downstream has not confirmed safe behavior in an isolated environment.
- **Maintenance signals unknown**: Last commit, release recency, and issue response quality are all unverified.
- **Permissions not yet enumerated**: File system scope, API key requirements, and network access boundaries need explicit verification.

Do not treat this pack as proof that prism-mcp is safe. Treat it as a constraint layer that forces the agent to ask before it escalates.

---

If this pack helps your agent work from evidence instead of guesses, star the repo so future updates are easier to find. Open an issue for bugs, usage questions, or new pitfall reports.

## Source Attribution

This pack was assembled by [Doramagic](https://doramagic.ai) as an independent capability asset.

- **Upstream**: https://github.com/dcostenco/prism-mcp
- **Upstream license**: Apache 2.0 (per `LICENSE` file in upstream)
- **Pack contents**: prompts, host instructions, evals, guardrails, and recovery notes
- **Relationship**: independent pack; not affiliated with or endorsed by dcostenco/prism-mcp unless explicitly stated

If you maintain the upstream project and want attribution changed or removed, open an issue in this repository.
