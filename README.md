# /security-audit — Security & Accessibility Audit for Claude Code

A Claude Code skill that runs a comprehensive security and accessibility audit of your codebase. Spawns 6 specialized agents across 6 phases: two auditors scan in parallel, findings are presented by severity for your approval, fixes are planned with blast radius analysis, applied one-at-a-time with git checkpoints, and independently verified.

## How It Works

```
Phase 1: Checkpoint
  git tag + stash uncommitted work + create evidence dir
        |
        v
Phase 2: Audit (parallel)
  sentinel scans security ----+
                               +--> findings collected
  a11y scans accessibility ---+
        |
        v
Phase 3: Report
  Findings grouped by severity (Critical > High > Medium > Low > Info)
  Presented with IDs (SEC-001, A11Y-001)
        |
        v
  === USER APPROVAL GATE ===
  Select: all | critical+high | specific IDs | none (audit-only)
        |
        v
Phase 4: Plan Fixes
  architect designs fix plan with blast radius + ordering
        |
        v
  === USER APPROVAL GATE ===
  Approve fix plan
        |
        v
Phase 5: Apply Fixes (sequential loop)
  For each fix:
    checkpoint commit -> surgeon implements -> inspector verifies
    VERIFIED -> next fix | FAILED -> rollback, retry once, skip
        |
        v
Phase 6: Final Report
  Executive summary, fixed/deferred/skipped tables, manual actions
```

Six agents drive the process:

| Agent | @name | What They Do |
|-------|-------|--------------|
| **Team Lead** | `audit-lead` | Orchestrates the workflow, presents findings, handles approvals |
| **Security Auditor** | `sentinel` | Scans 14 categories of security vulnerabilities |
| **Accessibility Auditor** | `a11y` | Scans for WCAG 2.2 AA compliance, ARIA, contrast, keyboard nav |
| **Fix Planner** | `architect` | Designs fixes with blast radius, dependencies, breaking changes |
| **Fix Implementer** | `surgeon` | Applies one fix at a time with precision |
| **Verifier** | `inspector` | Independently confirms each fix works, no regressions |

## What It Audits

### Security (14 Categories)

| Category | Examples |
|----------|----------|
| Hardcoded Secrets | API keys, tokens, passwords in source code |
| Injection | SQL, command, template, NoSQL injection |
| Auth & Authorization | Missing auth on endpoints, weak JWT config, broken sessions |
| XSS | `dangerouslySetInnerHTML`, unescaped output, missing CSP |
| CSRF | Missing tokens, permissive CORS |
| Insecure Dependencies | Known CVEs, outdated packages |
| Data Exposure | Sensitive data in responses, verbose errors, debug mode |
| Misconfiguration | Debug enabled, missing security headers, exposed config |
| File Handling | Path traversal, unrestricted uploads |
| Rate Limiting | Missing rate limits on auth/API, ReDoS patterns |
| Cryptographic Issues | Weak algorithms, hardcoded keys, insecure random |
| Logging Gaps | Missing auth event logging, sensitive data in logs |
| Docker & Infrastructure | Running as root, secrets in Dockerfiles, missing limits |
| Business Logic | Race conditions, IDOR, price manipulation |

### Accessibility (WCAG 2.2 AA)

| Category | Examples |
|----------|----------|
| Perceivable | Missing alt text, insufficient color contrast, text resize issues |
| Operable | Keyboard traps, missing focus indicators, no skip links |
| Understandable | Missing form labels, unclear error messages, inconsistent nav |
| Robust | Invalid ARIA usage, missing live regions, broken semantics |
| Anti-patterns | Divs as buttons, icon-only buttons without labels, tabindex > 0 |

## Prerequisites

- **Claude Code** with [Agent Teams](https://docs.anthropic.com/en/docs/claude-code) enabled
- A git repository (the skill creates checkpoint tags for safe rollback)

## Installation

### Quick Install (one command)

```bash
curl -fsSL https://raw.githubusercontent.com/Netropolitan/Claude-Security-Audit/main/install.sh | bash
```

This downloads the skill, places it in `~/.claude/skills/security-audit/`, and enables Agent Teams in your settings. Restart Claude Code after running it.

### Manual Install

#### 1. Enable Agent Teams

Agent Teams is required for this skill. Add the following to your `~/.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

If the file already exists, merge the `env` block into your existing settings. Restart Claude Code after making this change.

#### 2. Install the Skill

```bash
mkdir -p ~/.claude/skills/security-audit
cp skill/SKILL.md ~/.claude/skills/security-audit/SKILL.md
```

#### 3. Verify

Start a new Claude Code session and type `/security-audit` — you should see the skill activate and begin Phase 1.

### Uninstall

```bash
rm -rf ~/.claude/skills/security-audit
```

To also disable Agent Teams, remove the `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` line from `~/.claude/settings.json`.

## Usage

Invoke with `/security-audit` and optionally specify scope, focus, fix mode, and severity:

### Full audit of entire project

```
/security-audit
Run a full security and accessibility audit of this project
```

### Security-only audit of backend

```
/security-audit
Security audit only, focus on the backend API routes
Scope: backend/app/
Focus: security
```

### Accessibility audit of frontend

```
/security-audit
Check the frontend for accessibility issues, WCAG 2.2 AA compliance
Scope: frontend/src/
Focus: accessibility
```

### Audit-only (no fixes)

```
/security-audit
Audit the whole project but don't fix anything -- just give me the report
Fix mode: audit-only
```

### Critical and high only

```
/security-audit
Full audit but only show me critical and high severity findings
Severity threshold: high
Fix mode: full
```

## How the Agents Work

### sentinel (Security Auditor)
- Scans all 14 security categories systematically
- Reads actual code — doesn't guess from file names
- Produces structured findings with CWE references
- Always redacts actual secret values in reports

### a11y (Accessibility Auditor)
- Checks WCAG 2.2 AA compliance across frontend code
- Inspects JSX/TSX, CSS, HTML for real accessibility barriers
- Identifies anti-patterns like divs-as-buttons, missing labels, keyboard traps
- References specific WCAG success criteria

### architect (Fix Planner)
- Designs fixes ordered from least to most disruptive
- Analyzes blast radius — what else could break
- Flags breaking changes and manual-only actions
- Provides rollback plans for every fix

### surgeon (Fix Implementer)
- Applies exactly one fix at a time
- Follows existing code patterns and style
- Never touches unrelated code
- Team lead handles all git operations

### inspector (Verifier)
- Independently confirms the vulnerability/issue is resolved
- Checks for regressions in the fix's blast radius
- Provides VERIFIED or FAILED verdicts with evidence
- Failed fixes get one retry, then are deferred

## Safety Guarantees

| Guarantee | How |
|-----------|-----|
| **Full rollback** | Git checkpoint tag before any changes; `git reset --hard` to undo everything |
| **Per-fix rollback** | Checkpoint commit before each fix; failed fixes are reverted immediately |
| **No secret exposure** | All credentials/tokens redacted in findings and reports |
| **No remote push** | All changes stay local — you decide when to push |
| **User approval gates** | You approve which findings to fix AND the fix plan before any code changes |
| **Retry limit** | Max 2 attempts per fix, then deferred — no infinite loops |
| **Production detection** | Extra confirmation required if production environment detected |

## Evidence Trail

The skill saves all evidence to `security-audit-evidence/` in your project root:

| File | Contents |
|------|----------|
| `checkpoint.json` | Starting state (tag, branch, commit, stash status) |
| `security-findings.json` | Raw security findings from sentinel |
| `accessibility-findings.json` | Raw accessibility findings from a11y |
| `audit-report.json` | Compiled report sorted by severity |
| `fix-plan.json` | Approved fix plan with blast radius |
| `final-report.md` | Executive summary with fixed/deferred/skipped tables |

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Skill not found when typing `/security-audit` | Ensure `SKILL.md` is at `~/.claude/skills/security-audit/SKILL.md` and restart Claude Code |
| "Agent Teams not enabled" error | Add `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS: "1"` to `~/.claude/settings.json` and restart |
| Audit takes too long | Narrow the scope (`Scope: src/auth/`) or focus (`Focus: security`) |
| Fix failed verification | The fix is automatically deferred — check the final report for details |
| Want to undo all changes | Run `git reset --hard security-audit/checkpoint-...` (tag shown in the report) |

## License

MIT License. See [LICENSE](LICENSE) for details.
