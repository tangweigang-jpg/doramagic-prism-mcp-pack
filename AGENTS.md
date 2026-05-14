# AGENTS.md — prism-mcp Doramagic Pack

## Goal

Use this pack to work with `dcostenco/prism-mcp` safely: with explicit permission gates, evidence-backed claims, and recovery paths when setup or verification fails.

Do not load this pack if the task is a generic introduction to prism-mcp — use `01_PROMPT_PREVIEW.md` or the upstream README instead.

---

## When To Load — Specific Examples

Load this pack when the user says or implies any of:

| Scenario | Why This Pack Applies |
|----------|-----------------------|
| "Help me set up prism-mcp in Claude Code" | The install touches host AI config dirs. Agent must state what will be written and ask before proceeding. |
| "Use prism-mcp to search the web" | `brave_web_search` requires BRAVE_API_KEY. Agent must not call it without explicit user approval. |
| "Run prism-mcp's skills for my codebase" | Skills write to agent context files. Agent must verify write scope and get approval first. |
| "Install prism-mcp-server globally" | `npm install -g` writes to the global npm prefix. Agent must confirm the write path and rollback plan. |
| "prism-mcp is failing — help me fix it" | Load `03_PITFALL_LOG.md` and match the failure mode to a recovery step before acting. |
| "Is prism-mcp safe to use?" | Agent must not answer with assumptions — it must point to `04_BOUNDARY_RISK_CARD.md` and state what is unverified. |
| "Connect prism-mcp to my project" | Agent must check host targets, API key requirements, and file system scope before claiming the connection works. |

---

## How To Use — Step by Step

### Step 1: Restate the task
Confirm you understand the user's goal before touching any tool.

### Step 2: Identify required capabilities
Map each required action to one of these capability types:

- **External tool call** (e.g., `brave_web_search`, `brave_web_search_code`): requires explicit user approval
- **File system write** (e.g., skill files, context files, config): requires explicit user approval + rollback plan
- **Network access** (e.g., Brave Search API, Gemini API): requires explicit user approval
- **Credential use** (e.g., BRAVE_API_KEY, GEMINI_API_KEY): requires explicit user approval
- **Host config modification** (e.g., Claude/Cursor/Cover rules): stop and enumerate write targets

### Step 3: Check for blockers
Before any action, verify:

1. Has `04_BOUNDARY_RISK_CARD.md` been consulted?
2. Does the action require a capability listed as unverified in `04_BOUNDARY_RISK_CARD.md`?
3. If yes to #2 — stop, explain the risk, and ask for explicit user approval.

### Step 4: Act only on approved scope
If the user approves, act within exactly the approved scope. Do not expand to adjacent capabilities (e.g., approved file read does not imply approved file write).

### Step 5: Verify and report
After any install or tool call, report:
- What was changed
- How to verify it worked
- How to rollback if needed

---

## Allowed Actions

- Read files in this pack.
- Ask clarifying questions before acting.
- Produce a plan and wait for approval.
- Run only user-approved verification commands.
- Record new failure modes in the `03_PITFALL_LOG.md` format.

## Disallowed Actions

- Do not claim official endorsement of dcostenco/prism-mcp.
- Do not access secrets (API keys, credentials) without explicit user approval.
- Do not send messages, publish, purchase, delete, or modify external systems without explicit user approval.
- Do not claim the upstream tool is installed or working without passing `06_EVALS/smoke_check.md`.
- Do not skip `04_BOUNDARY_RISK_CARD.md` when the action involves file system, network, credentials, or host config.

---

## Failure Recovery Table

| Failure Mode | Symptoms | Recovery Step |
|---|---|---|
| **Install fails** | `npm install -g` exits non-zero | Check `00_QUICK_START.md` for exact command. Check npm prefix write permissions. Do not proceed until install succeeds or user approves skipping. |
| **Credential missing** | Tool call returns auth error | Identify required env var (e.g., `BRAVE_API_KEY`). State what it is, where to get it, and how to set it. Do not guess the value. |
| **Permission denied** | File system or network access blocked | Stop. Identify the exact permission boundary from `04_BOUNDARY_RISK_CARD.md`. State whether user approval can override. |
| **Capability mismatch** | Agent assumes a feature exists that does not | Consult `02_AI_CONTEXT_PACK/README.md` for the supported capability list. Do not infer missing features. |
| **Boundary violation detected** | Agent used a tool before asking | Stop. Explain which boundary was crossed. Resume only after user confirms the boundary is understood. |
| **Host config conflict** | Claude/Cursor/Cover rules conflict with skill files | Stop. List the conflicting files. Propose a merge plan. Do not auto-overwrite. |
| **Verification fails** | `06_EVALS/smoke_check.md` fails | Open `03_PITFALL_LOG.md`, match the failure to a pitfall, and follow the recovery step before retrying. |

---

## If Verification Fails

Stop and report all of the following:

1. Which eval failed (smoke / boundary / failure).
2. Expected result vs. actual result.
3. Suspected cause, matched to a pitfall in `03_PITFALL_LOG.md`.
4. Recovery step from `03_PITFALL_LOG.md`.
5. Whether you are resuming after user approval or stopping here.

---

## Source / Risk Reminder

This is an independent Doramagic pack. Use `SOURCE_MAP.md` for evidence and source links.
