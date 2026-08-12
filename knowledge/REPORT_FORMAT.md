# Report Format — Worked Example

This is a trimmed, realistic example of what `issues-found.md`, `how-to-fix.md`, and `verification-report.md` should look like. Match this level of specificity — real file:line references, real snippets, no generic filler.

---

## `issues-found.md` (excerpt)

```markdown
# WP.org Guideline Audit — my-plugin-slug
Generated: 2026-08-07 · Scanned: 214 PHP files, 18 JS files

## Summary
- 🔴 Blockers: 7
- 🟡 Fix required: 5
- 🟠 Advisory: 2
- **Verdict: Would be closed on WordPress.org review.**

---

### 🔴 Category 14 — Allowing Direct File Access (Missing ABSPATH Guard)
**3 found**

1. `includes/admin/licence-cta.php:1`
   ```php
   <?php
   // no ABSPATH check
   class Licence_CTA {
   ```
   **What's wrong:** File has top-level class instantiation later in the same file (`new Licence_CTA();` at line 40) with no guard against direct access.
   **Guideline:** WP.org detailed guidelines §4, direct-file-access requirement.

2. `templates/promo.php:1` — same issue, template is directly `include`-able and echoes HTML immediately.

3. `app/templates/documentation_page.php:1` — same issue.

---

### 🔴 Category 7 — Undocumented Use of a Third-Party / External Service
**2 found**

1. `inc/admin/class-jitsi-jwt-service.php:95`
   ```php
   wp_remote_post( $api_url, array(
       'headers' => array( 'Authorization' => 'Bearer ' . JITSI_SERVICE_API_TOKEN ),
   ) );
   // $api_url = 'https://jitsihosted.app/api/meeting/token?' . http_build_query($api_data)
   ```
   **What's wrong:** Sends meeting-token requests to Jitsi Hosted; `readme.txt` has no `== External services ==` section at all.
   **Guideline:** Guideline 6 (Serviceware) disclosure requirement.

2. `gutenberg-init.php:175` — loads the 8x8 JaaS external API script with no corresponding disclosure.

---

### ✅ Category 13 — HEREDOC / NOWDOC Syntax
No issues found.
```

---

## `how-to-fix.md` (excerpt — same finding numbers)

```markdown
# How to Fix — my-plugin-slug
Matches finding numbers in issues-found.md 1:1.

---

### 🔴 Category 14 — Allowing Direct File Access

**Finding 1** (`includes/admin/licence-cta.php:1`)
**Fix:**
```php
<?php
if ( ! defined( 'ABSPATH' ) ) exit; // Exit if accessed directly

class Licence_CTA {
```
**Why this fix works:** Blocks execution before any class/function calls run if the file is requested directly.
**Watch out for:** None — this is a purely additive, zero-risk change.

**Finding 2, 3** — identical fix pattern, applied at the top of each file.

---

### 🔴 Category 7 — Undocumented Use of a Third-Party / External Service

**Finding 1 & 2** (`inc/admin/class-jitsi-jwt-service.php:95`, `gutenberg-init.php:175`)
**Fix:** Add to `readme.txt`:
```
== External services ==

This plugin connects to Jitsi Hosted to create and manage video meetings.

It sends the meeting room name and configured moderator settings when a user starts or joins a meeting.

This service is provided by "Jitsi Hosted": https://jitsihosted.app/terms, https://jitsihosted.app/privacy

This plugin also loads the 8x8 JaaS external API (external_api.js) to embed the video conferencing interface. This script loads on every page where the meeting shortcode/block is used.

This service is provided by "8x8, Inc.": https://www.8x8.com/terms-of-service, https://www.8x8.com/privacy-policy
```
**Why this fix works:** Names both services, what's sent, when, and links required Terms/Privacy per Guideline 6.
**Watch out for:** Verify both URLs are currently live before submitting — WP.org checks these links on next review.
```

---

## `verification-report.md` (excerpt)

```markdown
# Verification Report — my-plugin-slug
Re-scanned: 2026-08-10 against issues-found.md from 2026-08-07

| # | Category | Status | Note |
|---|---|---|---|
| 1 | 14 — ABSPATH | ✅ Fixed | Guard present at top of file, before all other code. |
| 2 | 14 — ABSPATH | ✅ Fixed | |
| 3 | 14 — ABSPATH | ⚠️ Changed but still risky | Guard added but placed *after* a `require_once` on line 1 — reorder so the guard is the very first statement. |
| 4 | 7 — External services | ✅ Fixed | `== External services ==` section present, both services documented, links verified live. |

## Fresh scan — new findings since last audit
### 🟡 Category 5 — Out-of-Date Libraries (1 found)
1. `includes/appsero/Client.php:1` — still version 2.0.2, unchanged (was not in original findings list — pre-existing, missed in first pass; include it now).

## Verdict
**Not yet ready for re-submission.** 1 blocker-adjacent item (#3) needs the guard reordered; 1 new advisory item found on fresh scan.
```
