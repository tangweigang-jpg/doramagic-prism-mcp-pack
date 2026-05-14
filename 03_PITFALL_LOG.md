# Pitfall Log — dcostenco/prism-mcp

## CRITICAL — Top 3 Actionable Pitfalls

These three are the most likely to cause silent escalation or user harm. Each has an immediate recovery step.

---

### PITFALL A: Host Config Modification (MEDIUM)

**Trigger:** Install command writes to a Claude/Cursor/Codex/Gemini host config directory, or loads a Skill/rule file into the agent's working context.

**Immediate symptoms:**
- Claude/Cursor behavior changes after install (different responses, altered rules).
- `~/.claude`, `~/.cursor`, or similar directories are modified.
- Agent's context suddenly includes Skill files not present before.

**How to verify before proceeding:**
```bash
# List what npm install -g --dry-run would write (approximate)
npm install -g prism-mcp-server --dry-run

# Check for host config directory writes in upstream docs
grep -r "config" docs/ ~/.claude/ ~/.cursor/ 2>/dev/null | head -20
```

**Recovery step:** Stop. Enumerate all write targets. Present a rollback plan (e.g., `npm uninstall -g prism-mcp-server` + restore config files from backup). Proceed only after user confirms the rollback plan is acceptable.

**Stop condition:** If rollback plan is unclear or user cannot verify their config was backed up — stop here.

**Source:** capability.host_targets | `host_targets=mcp_host, claude, cursor` | https://github.com/dcostenco/prism-mcp#readme

---

### PITFALL B: Unverified Permissions / No Sandbox Install (MEDIUM)

**Trigger:** Downstream has not executed a sandbox install. The tool may have file system scope, API access, or credential requirements that are not yet documented.

**Immediate symptoms:**
- Agent assumes file read/write scope without checking.
- Agent calls `brave_web_search` or `brave_web_search_code` without checking for `BRAVE_API_KEY`.
- Agent assumes network access is permitted in the current environment.

**How to verify before proceeding:**
```bash
# Check what env vars the tool requires
grep -r "API_KEY\|secret\|credential" src/ .env.example 2>/dev/null | grep -v node_modules

# Check file system scope
ls ~/.prism* 2>/dev/null || echo "No prism config dir found"
cat .env.example 2>/dev/null || echo "No .env.example"
```

**Recovery step:** Before any tool call, state the required env var or permission. Ask: "This tool needs [X]. Do you have it set? Should I proceed?"

**Stop condition:** If any required credential is missing and user cannot provide it — stop here.

**Source:** risks.safety_notes | `No sandbox install has been executed yet` | https://github.com/dcostenco/prism-mcp#readme

---

### PITFALL C: Capability Assumption Without Verification (MEDIUM)

**Trigger:** Agent assumes a feature works based on README documentation, without running a verification step.

**Immediate symptoms:**
- Agent claims "prism-mcp is installed and working" after running `npm install`.
- Agent assumes a specific Skill (`adversarial-code-review`, `verification-planner`) is available without checking.
- Agent assumes `prism-mcp` is compatible with the current Claude Code version.

**How to verify before proceeding:**
```bash
# Verify the package installed
npm list -g prism-mcp-server 2>/dev/null | grep prism-mcp

# Verify the CLI is callable
npx prism-mcp-server --version 2>/dev/null || echo "CLI not callable"

# Check version against compatibility requirements
node --version
```

**Recovery step:** Treat all README claims as "supported" but not "verified." Run `06_EVALS/smoke_check.md` conceptually before claiming any capability works. If verification fails, follow the failure_check recovery path.

**Stop condition:** If smoke_check fails and there is no user-approved workaround — stop here.

**Source:** capability.assumptions | `README/documentation is current enough for a first validation pass` | https://github.com/dcostenco/prism-mcp#readme

---

## Full Pitfall Index

### Section 1: Configuration & Host Impact (High Priority)

| ID | Pitfall | Severity | Recovery |
|----|---------|----------|----------|
| A | Host config modification | medium | Enumerate write targets + rollback plan before install |
| C | Capability assumption without verification | medium | Run smoke_check before claiming any capability |

### Section 2: Security & Permissions (High Priority)

| ID | Pitfall | Severity | Recovery |
|----|---------|----------|----------|
| B | No sandbox install verified | medium | State required credentials; stop if missing |
| D | Downstream validation risk (no_demo) | medium | Do not soften or skip in documentation |
| E | Safety notes unverified | medium | Create explicit permission checklist before use |
| F | Scoring risk present | medium | Record in boundary card; flag for human review |

### Section 3: Maintenance & Trust Signals (Medium Priority)

| ID | Pitfall | Severity | Recovery |
|----|---------|----------|----------|
| G | Maintenance活跃度 unknown | medium | Check GitHub for recent commits, releases, issue responses |
| H | Issue/PR response quality unknown | low | Sample recent issues; if abandoned, warn user |
| I | Release节奏不明确 | low | Compare `package.json` version with GitHub releases |

---

## Pitfall Detail — All Items

### D: 下游验证发现风险项 (no_demo)

- **Severity:** medium
- **Evidence:** `downstream_validation.risk_items | no_demo; severity=medium`
- **Recovery:** Do not remove or soften this risk from any user-facing documentation. Flag for security review.

### E: 存在安全注意事项 (未验证沙箱安装)

- **Severity:** medium
- **Evidence:** `risks.safety_notes | No sandbox install has been executed yet`
- **Recovery:** Before first use, create an explicit permission checklist: file system scope, network access, credential requirements.

### F: 存在评分风险

- **Severity:** medium
- **Evidence:** `risks.scoring_risks | no_demo; severity=medium`
- **Recovery:** Record in `04_BOUNDARY_RISK_CARD.md`. If user is non-technical, flag for human review before proceeding.

### G: 维护活跃度 unknown

- **Severity:** medium
- **Evidence:** `evidence.maintainer_signals | last_activity_observed missing`
- **Recovery:** Run `gh api repos/dcostenco/prism-mcp` to get pushed_at and updated_at. If last commit is >6 months old, downgrade trust level.

### H: issue/PR 响应质量 unknown

- **Severity:** low
- **Evidence:** `evidence.maintainer_signals | issue_or_pr_quality=unknown`
- **Recovery:** Sample the 5 most recent issues. If >3 are closed without response, warn the user that maintainer responsiveness is low.

### I: 发布节奏不明确

- **Severity:** low
- **Evidence:** `evidence.maintainer_signals | release_recency=unknown`
- **Recovery:** Compare `package.json` version with GitHub releases. If they diverge, note that README may be stale.

---

## How to Add a New Pitfall

When you encounter a failure that is not yet in this log:

1. Name it with a letter (J, K, …) in the appropriate section.
2. State: trigger condition, symptoms, severity, recovery step, stop condition, and evidence source.
3. Add to the index table above.
