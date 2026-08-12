# Verification Report — {PLUGIN_SLUG}
Re-scanned: {DATE} against issues-found.md from {ORIGINAL_DATE}

| # | Category | Status | Note |
|---|---|---|---|
| {N} | {CATEGORY_N} — {NAME} | {✅ Fixed \| ❌ Still present \| ⚠️ Changed but still risky} | {one-line note; for ❌ include the current offending snippet} |

## Fresh scan — new findings since last audit
<!-- Use the same per-category format as issues-found-template.md for anything new. -->

### {SEVERITY_EMOJI} Category {N} — {CATEGORY_NAME} ({COUNT} found)
1. `{file}:{line}` — {description}

## Verdict
{"Ready for re-submission — zero blockers remain." | "Not yet ready for re-submission — {N} blocker(s) remain: {list}."}
