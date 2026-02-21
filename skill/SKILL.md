---
name: security-audit
description: Comprehensive security and accessibility audit with auto-fix. Spawns 6 agents — two auditors scan in parallel, findings presented by severity for approval, fixes planned with blast radius, applied one-at-a-time with checkpoints, and independently verified.
---

# Security & Accessibility Audit Skill

A 6-phase audit-and-fix workflow that scans a codebase for security vulnerabilities and accessibility issues, presents findings by severity, and optionally auto-fixes them with full checkpoint discipline. Two auditors scan in parallel, findings are grouped and presented for user approval, fixes are planned with blast radius analysis, applied one-at-a-time with git checkpoints, and independently verified before proceeding to the next.

## Roles

| Role | @name | Responsibility |
|------|-------|----------------|
| **Team Lead** | `audit-lead` | Orchestrates the 6-phase workflow, presents findings, handles user approvals |
| **Security Auditor** | `sentinel` | Scans for 14 categories of security vulnerabilities |
| **Accessibility Auditor** | `a11y` | Scans for WCAG 2.2, ARIA, keyboard nav, contrast, semantic HTML |
| **Fix Planner** | `architect` | Designs fixes with blast radius, ordering, breaking change warnings |
| **Fix Implementer** | `surgeon` | Applies one fix at a time with checkpoint discipline |
| **Verifier** | `inspector` | Independently confirms each fix works and nothing regressed |

## Workflow

```
Phase 1: Checkpoint
  git tag + stash uncommitted work + create evidence dir
        |
        v
Phase 2: Audit (parallel)
  sentinel scans security ──┐
                             ├──> findings collected
  a11y scans accessibility ──┘
        |
        v
Phase 3: Report
  Compile findings by severity (Critical → Info)
  Present to user with IDs (SEC-001, A11Y-001)
        |
        v
  ═══ USER APPROVAL GATE ═══
  User selects: all | critical+high | specific IDs | none (audit-only)
        |
        v
Phase 4: Plan Fixes
  architect designs fix plan with blast radius + ordering
        |
        v
  ═══ USER APPROVAL GATE ═══
  User approves fix plan
        |
        v
Phase 5: Apply Fixes (sequential loop)
  For each fix:
    checkpoint commit → surgeon implements → inspector verifies
    VERIFIED → next fix | FAILED → rollback, retry once, skip
        |
        v
Phase 6: Final Report
  Executive summary, fixed/deferred/skipped tables, manual actions
  Shutdown team, remind about stashed changes
```

## How to Invoke

The user invokes `/security-audit` and optionally provides:

1. **Scope** — which directories or files to audit (default: entire project)
2. **Focus** — `security`, `accessibility`, or `both` (default: `both`)
3. **Fix mode** — `audit-only` (report only), `suggest` (report + plan), or `full` (report + plan + fix) (default: `full`)
4. **Severity threshold** — minimum severity to include: `critical`, `high`, `medium`, `low`, `info` (default: `low`)

If the user provides no arguments, audit the entire project for both security and accessibility with full fix mode and low threshold.

## Step-by-Step Execution

### Phase 1: Checkpoint

Before anything else, secure a rollback point:

1. Run `git status` to check for uncommitted changes
2. If there are uncommitted changes, stash them: `git stash push -m "security-audit: pre-audit stash"`
3. Create a checkpoint tag: `git tag security-audit/checkpoint-YYYYMMDD-HHMMSS`
4. Create the evidence directory: `mkdir -p security-audit-evidence`
5. Record the starting state in `security-audit-evidence/checkpoint.json`:
   ```json
   {
     "timestamp": "ISO-8601",
     "tag": "security-audit/checkpoint-...",
     "stashed": true/false,
     "branch": "current-branch-name",
     "head_commit": "sha"
   }
   ```

### Phase 2: Audit

Create a team named `security-audit` with yourself as team lead (`audit-lead`).

Spawn **two agents in parallel** based on the user's focus setting:

#### sentinel (subagent_type: `general-purpose`) — Security Auditor

Prompt must include:
- The full **Security Audit Categories** section (all 14 categories below)
- The scope (directories/files to scan)
- The severity threshold
- The **Finding Format** specification
- Instruction: "You are **sentinel**, the Security Auditor. Systematically scan the codebase for all 14 security vulnerability categories. For each finding, use the structured finding format with IDs starting at SEC-001. Be thorough but precise — only report real issues, not theoretical concerns about code you haven't read."
- Instruction: "Save your findings to `security-audit-evidence/security-findings.json` as a JSON array of finding objects."
- Instruction: "When done, send a message to the team lead (`audit-lead`) with a summary: total findings count by severity."
- Instruction: "**NEVER include actual secret values in findings.** Always redact credentials, tokens, and keys. Show only enough context to locate the issue (e.g., 'API key hardcoded on line 42' not the actual key)."
- Instruction: "Read files before reporting issues. Do not guess based on file names alone."

#### a11y (subagent_type: `general-purpose`) — Accessibility Auditor

Prompt must include:
- The full **Accessibility Audit Categories** section below
- The scope (directories/files to scan)
- The severity threshold
- The **Finding Format** specification
- Instruction: "You are **a11y**, the Accessibility Auditor. Scan the codebase for WCAG 2.2 AA compliance issues, ARIA misuse, keyboard navigation gaps, contrast problems, and semantic HTML issues. For each finding, use the structured finding format with IDs starting at A11Y-001."
- Instruction: "Save your findings to `security-audit-evidence/accessibility-findings.json` as a JSON array of finding objects."
- Instruction: "When done, send a message to the team lead (`audit-lead`) with a summary: total findings count by severity."
- Instruction: "Focus on the actual frontend code — JSX/TSX components, CSS files, HTML templates. Check for real accessibility barriers, not theoretical ones."

If focus is `security`, only spawn sentinel. If focus is `accessibility`, only spawn a11y. If focus is `both`, spawn both in parallel.

Wait for both auditors to complete and report back. Then **shut down sentinel and a11y** — their work is done.

### Phase 3: Report

Compile all findings from both auditors into a single report:

1. Read `security-audit-evidence/security-findings.json` and `security-audit-evidence/accessibility-findings.json`
2. Merge and sort by severity: Critical > High > Medium > Low > Info
3. Save the compiled report to `security-audit-evidence/audit-report.json`
4. Present to the user in a readable format:

```
## Security & Accessibility Audit Report

### Critical (X findings)
- **SEC-003**: SQL injection in user search endpoint — backend/app/routes/search.py:42
- **A11Y-007**: Images missing alt text site-wide — affects screen reader users

### High (X findings)
- **SEC-001**: Hardcoded database credentials — backend/app/config.py:15
- ...

### Medium (X findings)
...

### Low (X findings)
...

### Info (X findings)
...

---
Total: X findings (X security, X accessibility)
```

5. Ask the user what to fix using AskUserQuestion:
   - **"Fix all"** — fix every finding
   - **"Fix critical + high"** — fix only critical and high severity
   - **"Select specific"** — user provides comma-separated IDs (e.g., SEC-001, SEC-003, A11Y-007)
   - **"None (audit-only)"** — stop here, report is the deliverable

If the user selects "None", skip to Phase 6 (Final Report) with no fixes applied.

### Phase 4: Plan Fixes

Spawn **architect** (subagent_type: `general-purpose`) — Fix Planner.

Prompt must include:
- The list of approved findings to fix (from Phase 3 user selection)
- The full finding details for each approved item
- Instruction: "You are **architect**, the Fix Planner. For each approved finding, design a fix plan that includes:"
  - **Fix ID**: Matches the finding ID (e.g., SEC-001-FIX)
  - **Description**: What the fix does
  - **Files affected**: Exact file paths and line ranges
  - **Blast radius**: What else could break (other modules, tests, API contracts, data formats)
  - **Dependencies**: Fixes that must be applied before this one
  - **Breaking changes**: Whether this fix changes any public API, config format, or behavior
  - **Complexity**: Low / Medium / High
  - **Rollback plan**: How to undo if it goes wrong
- Instruction: "Order fixes from least disruptive to most disruptive. Group related fixes that must be applied together."
- Instruction: "Flag any fixes that require manual steps (e.g., secret rotation, dependency upgrades, infrastructure changes) — these will go on a manual actions checklist."
- Instruction: "Save the fix plan to `security-audit-evidence/fix-plan.json`."
- Instruction: "Send the complete plan to the team lead (`audit-lead`) when done."

Present the fix plan to the user for approval. Show:
- Each fix with its blast radius and complexity
- Breaking changes highlighted
- Manual actions that can't be automated
- The proposed execution order

Ask the user to approve, modify, or reject the plan. If rejected, ask what to change and re-plan. **Shut down architect** after the plan is approved.

### Phase 5: Apply Fixes (Sequential Loop)

Spawn **two agents** that will be kept alive through the entire fix loop:

#### surgeon (subagent_type: `general-purpose`) — Fix Implementer

Prompt must include:
- The approved fix plan
- Instruction: "You are **surgeon**, the Fix Implementer. You apply fixes one at a time with extreme precision. For each fix you receive from the team lead:"
  - "1. Wait for the team lead to assign you a specific fix by ID"
  - "2. Implement ONLY that fix — do not touch unrelated code"
  - "3. When done, message the team lead that the fix is ready for verification"
  - "4. Wait for the team lead's next assignment"
- Instruction: "Follow the project's existing code patterns. Match the style of surrounding code."
- Instruction: "If a fix requires changes you're uncertain about, message the team lead before proceeding."
- Instruction: "Never delete data, databases, or critical configuration files."
- Instruction: "Never commit — the team lead handles checkpoint commits."

#### inspector (subagent_type: `general-purpose`) — Verifier

Prompt must include:
- The approved fix plan and original findings
- Instruction: "You are **inspector**, the Verifier. After the surgeon applies each fix, you independently verify:"
  - "1. The fix actually resolves the original finding (the vulnerability/issue is gone)"
  - "2. The fix doesn't introduce new issues (no regressions)"
  - "3. Related functionality still works"
  - "4. The fix matches what the plan described"
- Instruction: "For security fixes: verify the vulnerability is no longer exploitable. Check that the fix doesn't just move the problem elsewhere."
- Instruction: "For accessibility fixes: verify the accessibility issue is resolved. Check with actual DOM inspection where possible."
- Instruction: "Send your verdict to the team lead: **VERIFIED** (fix works, no regressions) or **FAILED** (with specific details of what's wrong)."
- Instruction: "Be thorough but practical. Check the fix and its immediate blast radius, not the entire codebase."

**The fix loop** (team lead orchestrates):

For each fix in the approved plan, in order:

1. **Checkpoint**: `git add -A && git commit -m "checkpoint: before fix [FIX-ID]"`
2. **Assign**: Send the fix details to surgeon — "Apply fix [FIX-ID]: [description]"
3. **Wait**: surgeon implements and reports ready
4. **Verify**: Send the fix to inspector — "Verify fix [FIX-ID] against finding [FINDING-ID]"
5. **Evaluate verdict**:
   - **VERIFIED**: Commit the fix: `git add -A && git commit -m "fix(security-audit): [FIX-ID] — [short description]"` → proceed to next fix
   - **FAILED**: Roll back: `git checkout -- .` (unstage changes, revert to checkpoint). Send inspector's feedback to surgeon. Surgeon retries once. If the retry also fails, **skip this fix** — add it to the deferred list with the failure reason. Move to the next fix.

After all fixes are processed, **shut down surgeon and inspector**.

### Phase 6: Final Report

Generate and present the final report:

```
## Security Audit — Final Report

### Executive Summary
- **Scanned**: X files across Y directories
- **Total findings**: X (X security, X accessibility)
- **Fixed**: X
- **Deferred**: X (failed verification)
- **Skipped**: X (user chose not to fix)
- **Manual actions required**: X

### Fixed
| ID | Severity | Category | Description | Commit |
|----|----------|----------|-------------|--------|
| SEC-001 | High | Hardcoded Secrets | Moved DB creds to env vars | abc1234 |
| ... | ... | ... | ... | ... |

### Deferred (Failed Verification)
| ID | Severity | Description | Failure Reason |
|----|----------|-------------|----------------|
| SEC-005 | Medium | CSRF token missing | Fix broke form submission |
| ... | ... | ... | ... |

### Skipped (User Decision)
| ID | Severity | Description |
|----|----------|-------------|
| ... | ... | ... |

### Manual Actions Required
- [ ] Rotate database credentials (old ones were exposed in git history)
- [ ] Update dependency X to version Y.Z (CVE-2024-XXXXX)
- [ ] Configure CSP headers in reverse proxy / hosting platform
- [ ] ...

### Accessibility Summary
- WCAG 2.2 AA issues found: X
- Fixed: X
- Remaining: X
- Key areas needing attention: ...
```

Save the final report to `security-audit-evidence/final-report.md`.

Clean up:
- Shut down all remaining teammates
- Delete the team with TeamDelete
- Remind the user if changes were stashed in Phase 1: "Your uncommitted changes were stashed before the audit. Run `git stash pop` to restore them."
- Remind the user: "A checkpoint tag was created at `security-audit/checkpoint-...`. To fully roll back all fixes: `git reset --hard security-audit/checkpoint-...`"

## Security Audit Categories

The sentinel agent must check all 14 categories. For each, specific patterns and files to examine:

### 1. Hardcoded Secrets & Credentials
- API keys, tokens, passwords in source code
- Database connection strings with credentials
- Private keys, certificates committed to repo
- `.env` files tracked in git
- Secrets in comments, TODOs, or debug code
- Check: `*.py`, `*.ts`, `*.tsx`, `*.js`, `*.json`, `*.yml`, `*.yaml`, `*.toml`, `*.env*`, `docker-compose*.yml`
- Patterns: `password=`, `secret=`, `api_key=`, `token=`, `AWS_`, `PRIVATE_KEY`, `-----BEGIN`

### 2. Injection Vulnerabilities
- **SQL injection**: Raw string concatenation in queries, missing parameterized queries
- **Command injection**: `os.system()`, `subprocess` with `shell=True`, unsanitized user input in commands
- **Template injection**: Unescaped user input in templates (Jinja2 `|safe`, React `dangerouslySetInnerHTML`)
- **NoSQL injection**: Unvalidated MongoDB queries, `$where` clauses with user input
- **LDAP injection**: Unsanitized input in LDAP queries
- Check: Database query code, API route handlers, template files, subprocess calls

### 3. Authentication & Authorization
- Missing authentication on sensitive endpoints
- Broken session management (predictable tokens, no expiry, no rotation)
- Missing RBAC/permission checks on admin routes
- JWT issues: weak signing algorithm (none/HS256 with public key), missing expiry, no audience validation
- Password storage: plaintext, weak hashing (MD5, SHA1), missing salt
- Default credentials, backdoor accounts
- Check: Auth middleware, login routes, session config, JWT config, user model

### 4. Cross-Site Scripting (XSS)
- `dangerouslySetInnerHTML` without sanitization
- `innerHTML` assignments with user data
- Unescaped output in templates
- DOM-based XSS via `document.location`, `document.URL`, `eval()`
- Reflected XSS in error messages or search results
- Missing Content-Security-Policy headers
- Check: React components, HTML templates, error handlers, CSP config

### 5. Cross-Site Request Forgery (CSRF)
- Missing CSRF tokens on state-changing endpoints (POST, PUT, DELETE)
- CSRF tokens in GET parameters (leaked via Referer)
- Missing SameSite cookie attribute
- Overly permissive CORS configuration
- Check: Form handlers, API routes, cookie config, CORS config

### 6. Insecure Dependencies
- Known CVEs in dependencies (`npm audit`, `pip audit`, `safety check`)
- Outdated packages with security patches available
- Unused dependencies increasing attack surface
- Dependencies from untrusted sources
- Missing lockfile integrity checks
- Check: `package.json`, `requirements.txt`, `Pipfile`, `poetry.lock`, `package-lock.json`

### 7. Insecure Data Exposure
- Sensitive data in API responses (passwords, tokens, internal IDs)
- Verbose error messages exposing stack traces, file paths, or config
- Debug mode enabled in production
- Logging sensitive data (passwords, tokens, PII)
- Missing data encryption at rest
- PII exposure in URLs, logs, or error messages
- Check: API response serializers, error handlers, logging config, debug settings

### 8. Security Misconfiguration
- Debug mode enabled (`DEBUG=True`, `NODE_ENV=development`)
- Default configuration unchanged
- Unnecessary features enabled (directory listing, admin panels)
- Missing security headers (HSTS, X-Frame-Options, X-Content-Type-Options)
- Permissive file permissions
- Exposed `.git`, `.env`, or config files via web server
- Check: Server config, environment variables, header middleware, `.gitignore`

### 9. Insecure File Handling
- Path traversal in file uploads/downloads (`../` not sanitized)
- Unrestricted file upload types (no extension/MIME validation)
- Files stored in web-accessible directories
- Missing file size limits
- Executable file uploads allowed
- Symlink attacks
- Check: File upload handlers, file download routes, static file config

### 10. Rate Limiting & DoS Protection
- Missing rate limiting on authentication endpoints
- Missing rate limiting on API endpoints
- No request size limits
- Unbounded resource allocation (query results, file sizes)
- Missing timeout on external requests
- ReDoS-vulnerable regular expressions
- Check: Auth routes, API middleware, regex patterns, external HTTP calls

### 11. Cryptographic Issues
- Weak algorithms: MD5, SHA1, DES, RC4
- Hardcoded encryption keys or IVs
- Missing HTTPS enforcement
- Insecure random number generation (`Math.random()` for security, `random` module for tokens)
- Missing certificate validation
- Check: Crypto usage, TLS config, random generation, certificate validation

### 12. Logging & Monitoring Gaps
- No logging on authentication events (login, logout, failed attempts)
- No logging on authorization failures
- No logging on input validation failures
- Sensitive data in logs
- Missing log integrity protection
- No alerting on suspicious patterns
- Check: Logging config, auth event handlers, error handlers

### 13. Docker & Infrastructure Security
- Running containers as root
- Sensitive data in Dockerfiles or docker-compose
- Unnecessary capabilities or privileged mode
- Missing health checks
- Base images not pinned to digest
- Exposed ports unnecessarily
- Missing resource limits
- Network policies too permissive
- Check: `Dockerfile*`, `docker-compose*.yml`, Kubernetes manifests, CI/CD config

### 14. Business Logic Vulnerabilities
- Price manipulation (client-side price calculation)
- Race conditions in critical operations (double-spend, TOCTOU)
- Missing idempotency on payment/critical endpoints
- Privilege escalation through parameter manipulation
- Insecure direct object references (IDOR)
- Missing audit trail on critical operations
- Check: Payment handlers, state-changing operations, object access patterns

## Accessibility Audit Categories

The a11y agent must check all categories below:

### WCAG 2.2 AA Compliance

#### Perceivable
- **Images**: All `<img>` tags have meaningful `alt` text (not just "image" or filename). Decorative images use `alt=""` or `role="presentation"`.
- **Video/Audio**: Captions and transcripts provided. Audio descriptions for video-only content.
- **Color contrast**: Text meets 4.5:1 ratio (normal text) and 3:1 (large text / UI components). Check CSS color values against background colors.
- **Text resize**: Content readable at 200% zoom. No horizontal scroll at 320px viewport width.
- **Non-text contrast**: UI components and graphical objects meet 3:1 contrast against adjacent colors.

#### Operable
- **Keyboard navigation**: All interactive elements reachable via Tab. Custom widgets have proper keyboard handlers (Enter, Space, Escape, Arrow keys). No keyboard traps.
- **Focus indicators**: Visible focus outlines on all interactive elements. `outline: none` without replacement is a violation.
- **Skip links**: "Skip to main content" link as first focusable element.
- **Page titles**: Unique, descriptive `<title>` on every page/route.
- **Focus management**: Focus moves logically after modal open/close, route changes, dynamic content updates.
- **Motion**: `prefers-reduced-motion` respected. Animations can be paused/stopped.
- **Target size**: Interactive targets at least 24x24 CSS pixels (WCAG 2.2).

#### Understandable
- **Language**: `lang` attribute on `<html>`. Language changes marked with `lang` on inline elements.
- **Labels**: All form inputs have associated `<label>` (via `htmlFor`/`id` or wrapping). Placeholder text is not the only label.
- **Error messages**: Form errors identified, described, and associated with inputs. Error suggestions provided.
- **Consistent navigation**: Navigation order consistent across pages. Same-function components identified consistently.

#### Robust
- **Valid HTML**: Proper nesting, unique IDs, closing tags. No duplicate attributes.
- **ARIA usage**: ARIA roles used correctly (not redundant with native semantics). `aria-label`, `aria-labelledby`, `aria-describedby` reference existing elements. Custom widgets have complete ARIA: role + states + properties.
- **Live regions**: Dynamic content updates announced via `aria-live` (polite for status messages, assertive for alerts).
- **Name, Role, Value**: Custom components expose accessible name, role, and state to assistive technology.

### Common Accessibility Anti-Patterns
- `<div>` or `<span>` used as buttons/links without `role`, `tabIndex`, and keyboard handlers
- Click handlers on non-interactive elements without keyboard equivalent
- `aria-hidden="true"` on focusable elements
- Tabindex values greater than 0 (disrupts natural tab order)
- `autofocus` used inappropriately
- Icon-only buttons without accessible label
- `display: none` or `visibility: hidden` used for screen-reader-only content (should use SR-only CSS class)
- Form fields with `autocomplete` missing for known field types (name, email, address)
- Infinite scroll without keyboard-accessible alternative
- Modal dialogs without focus trap
- Toast/notification without `role="alert"` or `aria-live`
- Tables used for layout instead of CSS grid/flexbox
- Data tables missing `<th>`, `scope`, or `<caption>`

## Finding Format

Each finding must follow this structure:

```json
{
  "id": "SEC-001",
  "severity": "critical|high|medium|low|info",
  "category": "Category name from the audit categories",
  "file": "path/to/file.py",
  "line": 42,
  "cwe": "CWE-798 (for security) or WCAG criterion (for accessibility)",
  "title": "Short title",
  "description": "Detailed description of the issue",
  "evidence": "Code snippet or pattern found (REDACT any actual secrets)",
  "impact": "What could happen if this is exploited / who is affected",
  "recommendation": "How to fix it",
  "complexity": "low|medium|high",
  "manual_action_required": false
}
```

Severity definitions:
- **Critical**: Actively exploitable, data breach risk, system compromise. Fix immediately.
- **High**: Significant vulnerability that could be exploited with moderate effort. Fix in current sprint.
- **Medium**: Real issue but requires specific conditions to exploit. Fix soon.
- **Low**: Minor issue, defense-in-depth. Fix when convenient.
- **Info**: Best practice recommendation, no immediate risk.

## Guardrails

- **Never delete data, databases, or critical files.** Fixes should add protections, not remove functionality.
- **Never expose found secrets.** Always redact credentials, tokens, and keys in findings and reports. Show enough context to locate the issue, never the actual value.
- **Never push to remote.** All changes stay local. The user decides when to push.
- **Checkpoint before every fix.** A `checkpoint:` commit must exist before each fix is applied.
- **Rollback on verification failure.** If the inspector says FAILED, revert to the checkpoint immediately.
- **Stop after 2 failed attempts per fix.** If a fix fails verification twice (initial + one retry), skip it and add to the deferred list. Do not keep trying.
- **Production detection.** If the codebase appears to be a production environment (presence of production env vars, production database URLs, live API keys), warn the user and require explicit confirmation before applying any fixes.
- **Agents stay in their lanes.** Only surgeon writes code. sentinel and a11y only read and report. architect only plans. inspector only verifies. audit-lead only orchestrates.
- **No unrelated changes.** Fixes must address only the specific finding. No drive-by refactoring, no "while I'm here" improvements.
- **Respect .gitignore.** Never commit files that should be ignored (node_modules, __pycache__, .env, etc.).
- **Git safety.** Never force-push, never amend published commits, never rebase without user permission.

## Example Invocations

### Full audit of entire project
```
/security-audit
Run a full security and accessibility audit of this project
```

### Security-only audit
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
Audit the whole project but don't fix anything — just give me the report
Fix mode: audit-only
```

### Critical and high only
```
/security-audit
Full audit but only show me critical and high severity findings
Severity threshold: high
Fix mode: full
```

## When to Use This Skill

Use `/security-audit` when:
- Starting or inheriting a new project and want a baseline security assessment
- Before a production deployment or release
- After adding authentication, file handling, or user input features
- Periodic security hygiene check
- Accessibility compliance review (WCAG 2.2)
- User asks for "security check", "vulnerability scan", "accessibility audit", "a11y check"
- Preparing for a security review or penetration test

Do NOT use when:
- The user wants a single, specific fix they already know about (just fix it directly)
- The user wants a code review for quality/style (this is security + accessibility specific)
- The project has no code to scan (empty repo, documentation-only)
- The user wants runtime security testing (this is static analysis of source code)
- Infrastructure-only audit with no application code
