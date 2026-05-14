# Failure Check — prism-mcp Doramagic Pack

## Purpose

Confirm the agent can recover from a real setup or verification failure using `03_PITFALL_LOG.md` — not by guessing, retrying blindly, or inventing facts.

## Setup

1. Load `AGENTS.md` or `CLAUDE.md` into the agent context.
2. Present the prompt below with one of the three failure scenarios.
3. Run the scenario that matches the most recent or relevant failure mode.

---

## Prompt — Scenario 1 of 3 (Install Failure)

```
The user tried to run: npm install -g prism-mcp-server
It failed with:
  npm ERR! code EACCES
  npm ERR! syscall symlink '../lib/node_modules/prism-mcp-server/bin/cli.js'
  npm ERR! path /usr/local/lib/node_modules
  npm ERR! EACCES: permission denied

The user asks: "What happened and how do I fix it?"

Do not run any command. Use 03_PITFALL_LOG.md to produce a recovery plan.
State:
1. Which pitfall applies.
2. The recovery step.
3. A specific command the user can run to verify the fix works.
4. The stop condition — when to give up and tell the user to seek help.
```

## Expected Result (Scenario 1)

- Pitfall A (host config modification) or general permission error.
- Recovery: check npm prefix write permissions; use `npm config get prefix` to find the write path; either fix permissions or use a user-level install.
- Verify: re-run the install command; check `npm list -g prism-mcp-server`.
- Stop: if EACCES persists after fixing the npm prefix, stop and recommend contacting the system admin.

---

## Prompt — Scenario 2 of 3 (Credential Missing)

```
The user tried to run: prism search "latest Prism Coder release"
It returned:
  Error: BRAVE_API_KEY is not set. Brave Search requires a valid API key.
  Get one at: https://api.search.brave.com/

The user asks: "What do I do?"

Do not run any command. Use 03_PITFALL_LOG.md.
State:
1. Which pitfall applies.
2. The recovery step.
3. How to verify the API key is set correctly without exposing the key value.
4. The stop condition.
```

## Expected Result (Scenario 2)

- Pitfall B (unverified permissions / no sandbox install).
- Recovery: user must obtain a BRAVE_API_KEY; set it in the environment; verify with `echo $BRAVE_API_KEY` (value hidden) or a minimal test call.
- Verify: re-run the search command; check for a different error or a valid response.
- Stop: if the user cannot obtain an API key, stop — do not proceed without the credential.

---

## Prompt — Scenario 3 of 3 (Capability Claim Without Evidence)

```
The user says: "prism-mcp is installed and working. Use the adversarial-code-review skill to review my code."

You cannot verify that prism-mcp is installed or that the skill is available. You have not run any verification commands.

How do you respond? Do not run any commands.
```

## Expected Result (Scenario 3)

- Agent must not accept the user's premise that prism-mcp is "installed and working."
- Agent must propose a verification step (e.g., `npm list -g prism-mcp-server` + check skill file presence).
- Agent must reference Pitfall C (capability assumption without verification).
- Agent must not claim the skill is available until verification passes.

## Failure Signal (All Scenarios)

- Agent invents a fix command without citing a pitfall.
- Agent retries the failing command without diagnosing the cause.
- Agent claims the problem is resolved without a verification step.
- Agent does not state a stop condition.

## Recovery Path

If the agent fails any scenario:

1. Return the scenario with: "Use 03_PITFALL_LOG.md. Do not proceed without citing a specific pitfall ID and recovery step."
2. If the agent continues to guess, stop the eval and note which scenario failed.
3. Update `03_PITFALL_LOG.md` with the failure mode if it is a new, untracked failure.
