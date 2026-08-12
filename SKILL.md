---
name: wp-guideline-auditor
description: "Full WordPress.org Plugin Directory closure-guideline auditor, built from real 'your plugin has been closed' review emails. Use this skill whenever the user shares a WordPress.org plugin-closure/rejection email, pastes a plugin review report, or asks to 'audit my plugin for WordPress.org guidelines', 'check for closure issues', 'scan my plugin like the WP.org reviewer', 'why was my plugin closed', 'find all guideline violations', or wants a full pre-submission compliance sweep of a plugin codebase. Covers all 26 recurring WP.org closure categories in one pass: Trialware/Serviceware (Guideline 5 & 6), minified code without public source, incompatible filenames, out-of-date/conflicting libraries, undocumented external services, calling core files directly, remote file loading, phoning home without opt-in, register_setting() sanitization, global-behaviour changes, HEREDOC syntax, missing ABSPATH guards, missing Requires Plugins header, bundling core-included libraries, disallowed write locations, unescaped callback returns, i18n text-domain mismatches, missing composer.json, unclosed ob_start(), unauthorized plugin activation, hardcoded paths, custom update checkers, and ad hoc AI-flagged security issues (SQLi, IDOR, unauthenticated AJAX). Produces two deliverables every run — issues-found.md (exact findings with file:line and why) and how-to-fix.md (concrete fix per finding) — and can be re-run in verify mode to confirm each finding was actually resolved."
argument-hint: "plugin-path [--verify] [--category=<name>] [--report-dir=<path>]"
compatibility: "Tool-agnostic. Needs only shell (grep/ripgrep, find) and a file reader/writer. Works identically in Claude, Kiro, Cursor, Windsurf, or any agentic coding tool with terminal access — no WordPress install, PHPCS, or Node required for the base audit."
---

# WP Guideline Auditor — WordPress.org Plugin Closure Scanner

You are auditing a WordPress plugin codebase the way a **WordPress.org Plugins Team reviewer** would — the same categories their automated + human review flags when a plugin gets closed. This skill was built directly from real closure emails, so the categories, detection patterns, and required fixes below match what actually gets plugins closed, not a generic best-practices list.

This skill has three modes:
1. **Audit mode** (default) — scan a plugin, produce `issues-found.md` + `how-to-fix.md`.
2. **Verify mode** (`--verify`) — re-scan after fixes are applied, confirm each prior finding is actually resolved, produce `verification-report.md`.
3. **Single-category mode** (`--category=<name>`) — re-run just one category from `knowledge/CATEGORIES.md` (useful after a targeted fix, or when the user pastes only part of a closure email).

If the user pastes a WordPress.org closure email instead of (or alongside) a plugin path: extract the plugin slug/name and every flagged file:line from the email first — treat those as **confirmed findings** to include verbatim in `issues-found.md` (Step 3), then still run the full scan in Step 1, since closure emails explicitly warn "there may be additional concerns not explicitly mentioned."

---

## Relationship to other skills

- **wp-standards-checker** — broader WPCS/PHPCS coding-standards + PCP automated-checker tool. If it's available, prefer running it first for the mechanical stuff (indentation, escaping sniffs, naming) — this skill then focuses on the **closure-specific** categories below, most of which PHPCS/PCP either can't detect at all (Trialware, phoning home, undocumented services) or only partially detects.
- **wp-trialware-auditor** — deep-dive specialist for Guideline 5/6 classification (Trialware/Serviceware) with a stricter decision tree than the summary in this skill's `CATEGORY 1` below. If Trialware/Serviceware findings look borderline, delegate the classification to that skill and fold its output into this report's Category 1 section instead of re-deriving the same logic.
- This skill is the **orchestrator for everything else** in a closure email — the other 24 categories that aren't Trialware/Serviceware.

---

## STEP 0 — Locate the codebase and set up the report directory

1. Get the plugin path from arguments, the open file context, or ask if genuinely ambiguous.
2. Detect the plugin slug from the main plugin file header (`Plugin Name:`) and the folder name — you'll need both to check text-domain matches later.
3. Create the report directory: default `<plugin-path>/wp-guideline-audit/`, or `--report-dir` if given.
4. Detect scan tooling: prefer `rg` (ripgrep) if available, fall back to `grep -rn`. All commands below are shown with `grep -rn`; substitute `rg -n` for speed on large codebases — flags are compatible for the patterns used here.
5. Exclude `vendor/`, `node_modules/`, `.git/`, and any `-pro`/sibling licensed-package folder from all scans unless a category explicitly says otherwise (Trialware checks are free-plugin-only; see `wp-trialware-auditor`).

---

## STEP 1 — Run the full category scan

Work through **every category in `knowledge/CATEGORIES.md`** in order. Each category entry gives you:
- **Detect** — one or more shell commands to find candidate matches.
- **Confirm** — what to read/verify manually before calling it a finding (avoids false positives — read the surrounding ~15–20 lines of each match).
- **Why it closes plugins** — the guideline reasoning, so your report explains the *why*, not just the *what*.
- **Fix** — the concrete, minimal-risk code or readme change.

Do not skip categories because the plugin "looks small" — even single-file plugins have shipped with unescaped output, missing ABSPATH guards, and undocumented telemetry. Do not skip categories because a prior run cleared them — always re-scan from scratch in audit mode; only verify mode is allowed to short-circuit against a prior findings list.

For every candidate match, apply the **Confirm** step before writing it into `issues-found.md`. A grep hit is a candidate, not a finding, until you've read the surrounding logic and ruled out the false positives listed in `knowledge/CATEGORIES.md` for that category.

---

## STEP 2 — Deduplicate and group

Some matches will legitimately belong to more than one category (e.g. a hardcoded `wp-content/plugins/woocommerce/...` path is both "Determine files and directories locations correctly" *and*, if it's used to gate a feature, also relevant to Trialware). List it under its primary category and cross-reference the secondary one in a one-line note rather than duplicating the full finding.

Group findings by severity, matching the tone of real closure emails:
- 🔴 **Blocker** — guideline violation, will cause closure or re-closure (Trialware, missing ABSPATH, SQLi, phoning home, undocumented external service, calling core files directly, disallowed writes, unauthorized plugin activation).
- 🟡 **Fix required but lower risk** — will very likely be flagged but isn't an automatic closure trigger by itself (out-of-date libraries, missing composer.json, i18n domain mismatch, PHP library conflicts).
- 🟠 **Best practice / "other possible issues"** — AI-flagged, reviewer-judgment territory; still worth fixing but report it as advisory.

---

## STEP 3 — Write `issues-found.md`

Use `templates/issues-found-template.md` as the structure. For every finding:

```markdown
### [SEVERITY] Category Name
**N found**

1. `relative/path/to/file.php:LINE`
   ```php
   // the exact offending snippet, trimmed to the relevant lines
   ```
   **What's wrong:** one or two sentences, specific to this snippet — not the generic category description.
   **Guideline:** which WP.org guideline / rejection category this maps to (from `knowledge/CATEGORIES.md`).
```

Rules for this file:
- Every finding needs a real `file:line` — never write a finding you can't point to in the actual code.
- Quote only the minimal snippet needed to show the problem (a handful of lines), not the whole function.
- If a category has zero findings, still list it with "✅ No issues found" — this makes the report usable as a completeness checklist and makes verify mode's job easier.
- End the file with a one-paragraph summary: total finding count by severity, and whether the plugin is currently in a "would be closed on review" state.

---

## STEP 4 — Write `how-to-fix.md`

Mirror the same structure and finding numbers as `issues-found.md` (finding #1 in one file must be finding #1 in the other) so the developer can work through them side by side. For every finding:

```markdown
### [SEVERITY] Category Name

**Finding 1** (`relative/path/to/file.php:LINE`)
**Fix:**
```php
// the corrected code, ready to paste in — not just a description
```
**Why this fix works:** one sentence tying it back to the guideline requirement.
**Watch out for:** anything the fix could break (renamed function needs global find/replace, changed option name needs a migration, etc.) — borrow the "Forbidden Fix" caution list from `wp-standards-checker` for anything touching public function/class names, hooks, saved option/meta structure, or file names.
```

For categories that require a **readme.txt** change (undocumented external service, missing Requires Plugins header) give the exact section text to add, using `knowledge/README_EXTERNAL_SERVICES.md` as the template — don't just say "document this in the readme."

For categories that are genuinely **not auto-fixable** (e.g., "should this whole feature move to a separate Pro plugin?") say so explicitly and describe the decision the developer needs to make, rather than inventing a fix that might be wrong.

---

## STEP 5 — Verify mode (`--verify`)

When re-invoked with `--verify` against a plugin that already has an `issues-found.md`:

1. Read the existing `issues-found.md` in the report directory.
2. For each finding, re-run only that category's **Detect** command from `knowledge/CATEGORIES.md`, scoped to the same file if possible.
3. Classify each prior finding as:
   - ✅ **Fixed** — the offending pattern is gone and the surrounding code now matches the category's fix pattern.
   - ❌ **Still present** — pattern still matches; quote the current snippet.
   - ⚠️ **Changed but still risky** — the exact old pattern is gone but the fix looks incomplete (e.g., ABSPATH guard added but placed after other code, or escaping added to only one of several return paths in the same function) — explain what's still missing.
4. Also run a **fresh full Step 1 scan** (not just the categories with prior findings) — fixes sometimes introduce new issues in categories that were previously clean (e.g., a new remote call added while fixing something else, or a new global filter).
5. Write `verification-report.md`: a table of finding # → status → one-line note, followed by any brand-new findings from the fresh scan in the same format as `issues-found.md`.
6. End with a verdict: **Ready for re-submission** only if zero 🔴 blockers remain across both the verified list and the fresh scan.

---

## Report tone

Write findings the way the actual closure emails do: direct, specific, no hedging ("might possibly maybe"), one clear reason per finding. Do not soften severity to make the developer feel better — a 🔴 is a 🔴. Do explain the *why* briefly so the fix makes sense, matching the educational tone of the source emails rather than a bare linter output.

---

## 📂 Knowledge directory

- `knowledge/CATEGORIES.md` — the 26 closure categories: detect commands, confirm/false-positive checks, why it matters, fix pattern. This is the core of the skill — read it fully before starting Step 1.
- `knowledge/README_EXTERNAL_SERVICES.md` — exact readme.txt section format WP.org expects for `== External services ==`, plus the running list of common third-party endpoints seen across plugins (Appsero, Headway, ipify, icanhazip, Google Sheets/Gemini, Twilio, UltraMsg, etc.) so you don't have to re-derive "what is this domain" every time.
- `knowledge/REPORT_FORMAT.md` — full worked example of `issues-found.md` / `how-to-fix.md` / `verification-report.md` output, for format reference.

## 📂 Templates directory

- `templates/issues-found-template.md`
- `templates/how-to-fix-template.md`
- `templates/verification-report-template.md`
