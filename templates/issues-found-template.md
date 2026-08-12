# WP.org Guideline Audit — {PLUGIN_SLUG}
Generated: {DATE} · Scanned: {FILE_COUNT_SUMMARY}

## Summary
- 🔴 Blockers: {N}
- 🟡 Fix required: {N}
- 🟠 Advisory: {N}
- **Verdict:** {"Would be closed on WordPress.org review." | "No blocking issues found — review 🟡/🟠 items before submission."}

---

<!-- Repeat this block for each of the 26 categories in knowledge/CATEGORIES.md, in order. -->

### {SEVERITY_EMOJI} Category {N} — {CATEGORY_NAME}
**{COUNT} found** <!-- or: No issues found -->

1. `{relative/path/to/file.php}:{LINE}`
   ```{php|js}
   {exact offending snippet, trimmed}
   ```
   **What's wrong:** {specific to this snippet}
   **Guideline:** {which WP.org guideline this maps to}

<!-- ...next finding... -->

---

<!-- end of category loop -->

## Closing notes
{Any cross-category observations — e.g. "most findings cluster in the Appsero telemetry integration; fixing Category 10 will likely also resolve several Category 7 items."}
