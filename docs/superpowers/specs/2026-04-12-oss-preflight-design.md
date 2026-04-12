# OSS Preflight — Design Spec

## Overview

A comprehensive Claude Code skill for pre-open-source-publish scanning. Detects secrets, PII, internal references, license issues, missing standard files, and git history leaks — all in one invocation.

**Name**: `oss-preflight`  
**Trigger**: `/oss-preflight` or manual invocation before open-sourcing  
**Target audience**: Individual developers and teams preparing code for public release  
**Distribution**: Published to skills.sh ecosystem  

## Parameters

| Param | Values | Default | Description |
|-------|--------|---------|-------------|
| `mode` | `quick` / `standard` / `strict` | `standard` | Scanning thoroughness |
| `path` | directory path | `.` (cwd) | Target directory |
| `exclude` | glob list | `[node_modules, vendor, *.min.js]` | Paths to skip |

## Execution Flow

```
Input → Determine mode → Parallel 6-layer scan → Aggregate & dedupe → Sort by severity → Terminal summary + File report
```

## Severity Levels

| Level | Meaning | Verdict Impact |
|-------|---------|----------------|
| CRITICAL | Must fix before open-sourcing | Blocks: `✗ NOT READY` |
| HIGH | Strongly recommended fix | Flags: `⚠ REVIEW REQUIRED` |
| MEDIUM | Suggested fix | Pass: `✓ READY (with suggestions)` |
| LOW | Optional improvement | Pass |

---

## Layer 1: Secrets & Credentials

**Goal**: Detect hardcoded keys, tokens, passwords, and certificates.

**Tool priority**:
1. `gitleaks` available → use it (150+ rules)
2. `trufflehog` available → supplement (700+ detectors, can verify liveness)
3. Neither → Claude native scan (grep regex + context analysis)

**Native scan patterns**:

| Category | Pattern |
|----------|---------|
| AWS | `AKIA[0-9A-Z]{16}`, `aws_secret_access_key` |
| GCP | `AIza[0-9A-Za-z-_]{35}`, service account JSON |
| Azure | `DefaultEndpointsProtocol=`, `AccountKey=` |
| GitHub | `ghp_`, `gho_`, `ghs_`, `github_pat_` |
| Generic API Key | `sk-`, `sk_live_`, `pk_live_` (Stripe), `xoxb-` (Slack) |
| Private Keys | `-----BEGIN (RSA\|EC\|DSA\|OPENSSH) PRIVATE KEY-----` |
| Database URLs | `mysql://`, `postgres://`, `mongodb+srv://` with passwords |
| High-entropy strings | Base64/Hex 40+ chars in assignment context |
| Generic password | `password\s*=\s*['"][^'"]+`, `passwd`, `secret` assignments |

**False positive suppression**:
- Exclude placeholders: `xxx`, `your-key-here`, `<placeholder>`, `example`
- Exclude test fixtures with mock values (configurable)
- Exclude known public keys (e.g., Stripe test keys `sk_test_`)

**Severity**: All CRITICAL

---

## Layer 2: PII & Personal Data

**Goal**: Detect personally identifiable information in code, config, comments, and test data.

| Category | Pattern | Severity |
|----------|---------|----------|
| Email | Real email pattern (exclude `example.com`, `test.com`) | HIGH |
| Phone (CN) | `1[3-9]\d{9}` | HIGH |
| Phone (Intl) | `+\d{7,15}` | HIGH |
| ID Number (CN) | 18-digit `\d{17}[\dXx]` | CRITICAL |
| SSN (US) | `\d{3}-\d{2}-\d{4}` | CRITICAL |
| Bank Card | 13-19 digits passing Luhn check | CRITICAL |
| Physical Address | Chinese address with province/city/district pattern | MEDIUM |
| Real Names | Hardcoded names in comments (not git config) | MEDIUM |
| Public IP | Non-reserved IPv4 (exclude `127.x`, `10.x`, `192.168.x`) | HIGH |

**Context awareness**:
- In `test/`/`mock/`/`fixture/` paths → downgrade one level but still flag
- In comments (`// TODO: contact xxx@company.com`) → HIGH
- In `package.json` `author` field → flag but don't block (expected)
- In log statements (`console.log`, `logger.info`) → extra runtime leak warning

**False positive suppression**:
- Exclude RFC 5321 example domains
- Exclude format descriptions ("格式为：xxx-xxxx-xxxx")
- Exclude obvious fake data (`John Doe`, `13800138000`, `000-00-0000`)

---

## Layer 3: Internal References

**Goal**: Detect leaked internal infrastructure references that expose attack surface.

| Category | Pattern | Severity |
|----------|---------|----------|
| Internal domains | `*.internal`, `*.local`, `*.corp`, `*.intranet` | HIGH |
| Internal URLs | `http(s)://10.x`, `172.16-31.x`, `192.168.x` | HIGH |
| Internal services | `localhost:non-standard-port`, `*.svc.cluster.local` (K8s) | MEDIUM |
| Internal API paths | `/api/internal/`, `/admin/` with internal domains | HIGH |
| Internal tool links | `jira.company.com`, `confluence.*`, `gitlab.internal` | MEDIUM |
| Network topology comments | Comments describing internal infra | MEDIUM |
| Internal mailing lists | `team-xxx@company.com`, `dev@internal.org` | MEDIUM |
| Hardcoded hostnames | `prod-db-01`, `staging-redis` | HIGH |

**Smart judgment**:
- Distinguish config examples vs real addresses (check `.example` files, README)
- `localhost:3000` in dev docs → LOW
- K8s service names in Helm chart/manifests → expected, adjust level by file type

**Configuration**:
- `internal_domains`: user-declared internal domain suffixes (e.g., `["mycompany.internal", "mc.local"]`)
- With config → exact match; without → generic pattern scan

---

## Layer 4: License & Legal

**Goal**: Ensure correct open-source license, dependency compatibility, no copyright conflicts.

| Check | Description | Severity |
|-------|-------------|----------|
| LICENSE file exists | Root has `LICENSE`/`LICENSE.md`/`COPYING` | CRITICAL (strict) / MEDIUM (standard) |
| LICENSE content valid | Recognizable as standard OSS license | MEDIUM |
| Package declaration consistent | license field in manifest matches LICENSE file | MEDIUM |
| Dependency license compatibility | Check dep tree licenses against project license | HIGH |
| Copyright year | LICENSE copyright year >2 years stale | LOW |
| Third-party code attribution | Copy-pasted code retains original license headers | HIGH |
| NOTICE file | Apache-2.0 projects need NOTICE (strict mode) | MEDIUM |

**Compatibility matrix**:

```
MIT project:
  ✓ MIT, BSD-2, BSD-3, ISC, Apache-2.0, Unlicense, CC0
  ✗ GPL-2.0, GPL-3.0, AGPL (copyleft, incompatible)
  ⚠ LGPL (dynamic link OK, static needs care)

Apache-2.0 project:
  ✓ MIT, BSD, ISC, Apache-2.0, Unlicense
  ✗ GPL-2.0 (one-way incompatible), AGPL
  ⚠ GPL-3.0 (compatible but needs attention)

GPL-3.0 project:
  ✓ Almost all open-source licenses
  ✗ Proprietary, GPL-2.0-only
```

**Dependency scan strategy**:
- Node: parse `node_modules/*/package.json` license field
- Python: parse `requirements.txt` + `pip-licenses` (if available)
- Rust: parse `Cargo.lock` + `cargo-license` (if available)
- Fallback: Claude reads lock files + known license database inference

---

## Layer 5: Open Source Standards

**Goal**: Ensure project has standard files and structure expected by the OSS community.

| Check | Description | Severity |
|-------|-------------|----------|
| README.md | Exists, non-empty, has description + install + usage | MEDIUM |
| README quality | Has: intro, install steps, usage example, license badge | LOW |
| .gitignore | Exists, covers language/framework artifacts | MEDIUM |
| CONTRIBUTING.md | Contribution guide (strict: required) | LOW (standard) / MEDIUM (strict) |
| CODE_OF_CONDUCT.md | Code of conduct (strict mode) | LOW |
| CHANGELOG.md | Changelog (strict mode) | LOW |
| SECURITY.md | Vulnerability reporting process (strict mode) | LOW (standard) / MEDIUM (strict) |
| .github/ templates | Issue/PR templates (strict mode) | LOW |

**Smart checks**:

README content analysis:
- Scaffold placeholder content still present?
- Internal references (internal wiki links)?
- Missing license declaration section?

.gitignore coverage:
- Detect language from actual files → infer what should be ignored
- Check for missing: `.env*`, `*.log`, IDE configs (`.idea/`, `.vscode/`), OS files (`.DS_Store`, `Thumbs.db`)
- Check for over-ignoring (source directories in gitignore)

Package metadata:
- `package.json` / `pyproject.toml` / `Cargo.toml` has: `description`, `repository`, `homepage`, `keywords`
- `private: true` flag that should be removed

---

## Layer 6: Git History

**Goal**: Detect sensitive information once committed but later deleted — still recoverable via `git log`.

**Tool priority**:
1. `trufflehog git file://. --only-verified` (if available)
2. `gitleaks detect --source . --log-opts="--all"` (if available)
3. Claude native: scan recent 50 commits' diffs matching Layer 1 patterns

**Native scan commands**:
```bash
git log --all --diff-filter=D -p -- '*.env*' '*.pem' '*.key'
git log --all -p -S "password" --since="1 year ago"
git log --all -p -S "AKIA"
```

| Check | Description | Severity |
|-------|-------------|----------|
| Historical secrets | API key/secret once committed then deleted | CRITICAL |
| Deleted sensitive files | `.env`, `*.pem`, `credentials.json` in history | CRITICAL |
| Large file history | Binary files >10MB still in repo storage | LOW |
| Author info | `git log` author emails are internal addresses | MEDIUM |

**Remediation guidance**:
- Historical leak found → suggest `git-filter-repo` or `BFG Repo-Cleaner`
- Fresh open-source (migrating from internal) → suggest squash to clean initial commit
- Internal author emails → suggest `git filter-repo --mailmap` rewrite

**Mode limits**:
- `quick`: skip this layer entirely
- `standard`: scan last 50 commits
- `strict`: scan full history (`--all`)

---

## Output

### Terminal Summary

```
═══════════════════════════════════════════════
  OSS Preflight Report — mode: standard
═══════════════════════════════════════════════

  CRITICAL  3 issues (must fix before open-sourcing)
  HIGH      7 issues
  MEDIUM    4 issues
  LOW       2 issues

─── CRITICAL ───────────────────────────────────
  [secrets]  src/config/db.ts:14 — Hardcoded PostgreSQL password
  [secrets]  .env.production — File should not exist in repo
  [history]  commit a3f2c1d — AWS key exposed, later deleted

─── HIGH ───────────────────────────────────────
  [pii]      tests/fixtures/users.json:3 — Real phone number
  [internal] src/api/client.ts:42 — Internal URL api.corp.internal
  ...

═══════════════════════════════════════════════
  Verdict: ✗ NOT READY for open-source release
  Full report: ./oss-preflight-report.md
═══════════════════════════════════════════════
```

### Verdict Logic

- Any CRITICAL → `✗ NOT READY`
- No CRITICAL but has HIGH → `⚠ REVIEW REQUIRED`
- Only MEDIUM/LOW → `✓ READY (with suggestions)`

### Full Report File (`oss-preflight-report.md`)

```markdown
# OSS Preflight Report
- Date / Mode / Path / Verdict

## Summary Table

## Layer 1: Secrets & Credentials
### Findings (each: file:line, content summary, fix suggestion)

## Layer 2–6 ... (same structure)

## Recommended Actions (prioritized fix steps)
```

---

## Configuration File (`.oss-preflight.yml`)

Optional project-level config:

```yaml
mode: standard
exclude:
  - node_modules
  - vendor
  - "*.min.js"
internal_domains:
  - mycompany.internal
  - mc.local
allowed_emails:
  - oss-team@mycompany.com
skip_layers:
  - history
scan_tests: false
```

---

## Mode Comparison

| Layer | quick | standard | strict |
|-------|-------|----------|--------|
| 1. Secrets | ✓ | ✓ | ✓ |
| 2. PII | ✓ | ✓ | ✓ |
| 3. Internal Refs | ✓ | ✓ | ✓ |
| 4. License | ✗ | ✓ | ✓ + compatibility matrix |
| 5. OSS Standards | ✗ | ✓ | ✓ + all optional files |
| 6. Git History | ✗ | Last 50 commits | Full history |
