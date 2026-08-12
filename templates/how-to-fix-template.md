# How to Fix — {PLUGIN_SLUG}
Matches finding numbers in issues-found.md 1:1. Work through 🔴 items first.

---

<!-- Repeat this block for each category that has findings in issues-found.md. -->

### {SEVERITY_EMOJI} Category {N} — {CATEGORY_NAME}

**Finding {N}** (`{relative/path/to/file.php}:{LINE}`)
**Fix:**
```{php|js}
{corrected code, ready to paste in}
```
<!-- OR, for readme.txt-only fixes: -->
**Fix:** Add to `readme.txt`:
```
{exact section text}
```
**Why this fix works:** {one sentence tying back to the guideline requirement}
**Watch out for:** {anything the fix could break — renamed function needs global find/replace, changed option name needs a migration path, file rename needs every reference updated, etc. Write "None — purely additive, zero-risk change." when genuinely true.}

<!-- ...next finding... -->

---

<!-- end of category loop -->

## Not auto-fixable — needs a developer decision
{List anything from issues-found.md that isn't a mechanical fix — e.g. "should the locked social-share module move to a separate Pro plugin, or become fully free?" Describe the decision, not a guess at the answer.}
