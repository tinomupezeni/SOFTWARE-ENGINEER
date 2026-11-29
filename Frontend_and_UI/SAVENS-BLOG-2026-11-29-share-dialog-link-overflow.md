# Share Article Link Overflows Its Container in the Share Dialog

**Date:** 2026-11-29
**Project:** SAVENS-BLOG
**Environment:** Production/Development (CSS-only bug, reproducible anywhere)
**Severity:** Low
**Status:** Resolved

## Summary
In `ShareDialog`, the "Page Link" row is meant to truncate a long article
URL with an ellipsis so it stays inside its bordered box next to the copy
button. Instead the URL text overflowed the box, making the link hard to
read and overlapping/crowding the copy button.

## Symptoms
- Opening "Share Article" on any post with a reasonably long slug shows the
  URL spilling past the right edge of its rounded container.
- The link is visually uncontained, making it harder to read or select.

## Environment Details
- **Server/Host:** N/A (frontend-only rendering bug)
- **Services Affected:** `apps/web` (savens-blog frontend), `ShareDialog`
  component used from article pages
- **Related Components:** `apps/web/src/components/articles/ShareDialog.tsx`
- **Time First Observed:** Reported by user 2026-11-29

## Investigation Steps

### 1. Initial Diagnosis
Opened `ShareDialog.tsx` and found the link row already had `truncate` on
the `<span>` holding `shareUrl`, so the expectation was that long URLs
should already ellipsize.

### 2. Root Cause Analysis
The `<span>` with `truncate` sits as a flex item inside a `flex` row
(`flex h-11 flex-1 items-center justify-between ...`). Flex items default
to `min-width: auto`, which lets an item grow to its content's intrinsic
width regardless of `overflow`/`text-overflow` CSS — so `truncate`
(`overflow: hidden; text-overflow: ellipsis; white-space: nowrap`) never
actually constrains the span's width inside a flex container unless the
item is also given `min-width: 0`.

### 3. Key Findings
- `truncate` alone does nothing useful on a flex child; it needs
  `min-w-0` (or an explicit `max-width`) on that child, and ideally a
  `flex-1` so it claims the remaining row width predictably.
- The copy button next to it wasn't `shrink-0`, so in a tight layout it
  could also get squeezed by the overflowing sibling.

## Root Cause
`truncate` was applied to a flex item without `min-width: 0`, so the
browser's flexbox default (`min-width: auto`) let the span size to its
full text content instead of respecting the ellipsis truncation.

## Prevention / Rule
**Guardrail:** Add an ESLint rule (or a code-review checklist item for
this component family) requiring `min-w-0` on any flex child that also
has `truncate`/`line-clamp` — a `tailwindcss` plugin or custom lint rule
that flags `truncate` co-occurring with a flex parent and no `min-w-0`
sibling class would catch this mechanically.

This closes the gap because the bug is specifically the "`truncate`
without `min-w-0` inside flex" pattern — a lint rule tied to that exact
pattern prevents it recurring in any other flex/truncate pairing in the
codebase, not just this one component.

## Solution

### Immediate Fix
Edited `apps/web/src/components/articles/ShareDialog.tsx`:
- Added `min-w-0` to the row's flex container.
- Added `min-w-0 flex-1` to the `<span>` holding `shareUrl` (was just
  `truncate pr-4 font-mono text-xs`).
- Added `shrink-0` to the copy `Button` so it can't be compressed by its
  sibling.

```diff
- <div className="flex h-11 flex-1 items-center justify-between rounded-lg border border-input bg-muted/50 px-3 py-2 text-sm">
-   <span className="truncate pr-4 font-mono text-xs">{shareUrl}</span>
-   <Button ... className="h-8 w-8 p-0 hover:bg-background" ...>
+ <div className="flex h-11 min-w-0 flex-1 items-center justify-between rounded-lg border border-input bg-muted/50 px-3 py-2 text-sm">
+   <span className="min-w-0 flex-1 truncate pr-4 font-mono text-xs">{shareUrl}</span>
+   <Button ... className="h-8 w-8 shrink-0 p-0 hover:bg-background" ...>
```

### Long-term Fix
No further changes needed — this was a self-contained CSS fix. Consider
the lint-rule guardrail above if this pattern shows up again elsewhere.

## Prevention
- [ ] Configuration changes needed — N/A
- [ ] Monitoring/alerts to add — N/A
- [ ] Documentation to update — N/A
- [x] Code changes required — done, see Immediate Fix

## Related Issues
- None

## References
- `apps/web/src/components/articles/ShareDialog.tsx`

---

**Resolved By:** Tinotenda Mupezeni (with Claude Code)
**Time to Resolution:** < 15 minutes
