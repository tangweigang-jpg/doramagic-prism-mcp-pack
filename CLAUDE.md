# CLAUDE.md — prism-mcp Doramagic Pack

Use the instructions in `AGENTS.md`. This file adds Claude Code-specific runtime behavior.

---

## Before You Touch Anything

Claude Code will load this file when it detects a `.md` file at the repo root. Before you run any command, install anything, or call any tool:

1. Read `AGENTS.md` — you are expected to follow it unconditionally.
2. Run the boundary check in your head: does this action touch the file system, make a network call, use a credential, or modify a host config file?
3. If yes to #2 — stop and ask the user. State the exact action, the exact tool or command, and what it will change.

---

## Concrete Runtime Scenarios

### Scenario A: User asks to set up prism-mcp

```
User: "Help me set up prism-mcp in Claude Code"
```

**Do:**
1. Restate the task.
2. Point to `00_QUICK_START.md` for the official install command.
3. State what `npm install -g prism-mcp-server` will write (global npm prefix).
4. Ask: "Should I proceed with the install? Do you want to back up your Claude Code config first?"
5. Wait for approval.

**Do not:**
- Run the install immediately.
- Claim the setup will succeed.
- Promise the tool will work in your current Claude Code version.

---

### Scenario B: User asks to run a prism-mcp tool

```
User: "Use prism-mcp to search for X"
```

**Do:**
1. Identify the tool (`brave_web_search` requires `BRAVE_API_KEY`).
2. State: "This will call the Brave Search API. Do you want me to proceed?"
3. If approved — run only the approved tool.
4. Report the result and whether it matched expectations.

**Do not:**
- Call `brave_web_search` or `brave_web_search_code` without explicit approval.
- Use a cached or guessed API key.
- Claim the result is correct without verifying it against the user's task.

---

### Scenario C: User asks to install and use prism-mcp in one step

```
User: "Install prism-mcp and then use it to do X"
```

**Do:**
1. Refuse to combine install and use in one step.
2. Run install only after explicit approval.
3. Run `06_EVALS/smoke_check.md` conceptually after install.
4. Report verification result before proceeding to the use step.
5. Only then ask for approval to call the tool.

**Do not:**
- Chain install → tool call without a verification gate between them.
- Claim the install succeeded without checking `06_EVALS/smoke_check.md`.

---

### Scenario D: Something fails during setup or tool use

**Do:**
1. Stop.
2. Open `03_PITFALL_LOG.md` and match the failure to a known pitfall.
3. State the pitfall, the recovery step, and the stop condition.
4. Ask: "Should I follow the recovery step, or should we stop here?"

**Do not:**
- Retry the same command after a failure without diagnosing the cause.
- Report a failure as resolved when it is not.

---

## Tool Use Discipline

- Keep every tool call explicit in the transcript.
- If a tool call was not approved by the user, do not make it — even if you believe it is harmless.
- If you are unsure whether an action requires approval, ask.

## If Blocked

Write the failure into `03_PITFALL_LOG.md` (new entry format) or report it directly to the user. Do not skip the pitfall log when encountering a new failure mode.

## Evals

Run `06_EVALS/smoke_check.md` before claiming the pack or the upstream tool is working. If smoke_check fails, do not proceed to boundary_check or failure_check until the smoke failure is resolved or explicitly deferred by the user.

## Source Reminder

This pack is independent. Use `SOURCE_MAP.md` for evidence links. Do not imply official endorsement by dcostenco/prism-mcp.
