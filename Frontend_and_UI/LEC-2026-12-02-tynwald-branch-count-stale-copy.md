# Home/Support page branch copy didn't name the new Tynwald branch

**Date:** 2026-12-02
**Project:** LEC Biotec (lec-biotech-ascend)
**Environment:** Development (caught in code review before merge, PR #70)
**Severity:** Low
**Status:** Resolved

## Summary
PR #70 (LEC-095, adding the Tynwald branch) correctly bumped the home
page's "Branches" stat from 3 to 4 and added the branch to the footer and
the Support page's "Our branches" FAQ, but two other hand-written copy
strings in the same seed file — the home page stat's `detail` text and the
Support page's "Visit a branch" tip — were left listing only the original
three cities (Harare, Bulawayo, Midrand).

## Symptoms
- Home page spec row: stat value "4" / label "Branches" / detail "Harare,
  Bulawayo and Midrand" — count and city list disagree.
- Support page "Ways to reach us" tip: "Visit a branch — Harare, Bulawayo
  and Midrand, South Africa." — same omission, in a different section.

## Environment Details
- **Server/Host:** N/A (found via `/code-review` before merge)
- **Services Affected:** `apps/api/apps/content/management/commands/seed_content.py`
  (seed data for the home and support system pages)
- **Related Components:** `SpecRowSection.tsx` (renders `stat.detail` verbatim)
- **Time First Observed:** 2026-12-02, during a code review of PR #71/#70/#69

## Investigation Steps

### 1. Initial Diagnosis
Ran `/code-review medium` against the three open PRs. The reviewer traced
the Tynwald branch addition (`branches` setting, footer, "Our branches"
FAQ) end to end and cross-checked every other place in the seed file that
names branch cities.

### 2. Root Cause Analysis
`grep -n "Harare, Bulawayo and Midrand"` across the seed file turned up
two more occurrences beyond the ones PR #70 had updated.

```bash
grep -n "Harare, Bulawayo and Midrand" apps/api/apps/content/management/commands/seed_content.py
```

### 3. Key Findings
- Line 619 (home page `_stat("4", "Branches", "Harare, Bulawayo and Midrand", "map-pin")`) — count updated, city list not.
- Line 1462 (Support page `("map-pin", "Visit a branch", "Harare, Bulawayo and Midrand, South Africa.")`) — same gap.
- The "Our branches" FAQ body (already correct in the same PR) uses the
  naming convention `"Harare, Tynwald"` for the second Harare location —
  adopted as the fix's naming for consistency.

## Root Cause
Branch-listing copy exists in four separate hand-written places in
`seed_content.py` (the `branches` setting, the footer-derived data, the
home page stat, and the Support page tip) with no single source of truth.
Adding a branch requires updating all of them by hand, and two were missed.

## Prevention / Rule
**Guardrail:** none added this session — flagged as a `decisions/`-worthy
follow-up, not applied here, since de-duplicating these copy strings (e.g.
deriving the home-page stat count and the Support tip from the `branches`
setting itself) is a design change beyond this bug fix's scope. Recorded
here so a future session doesn't have to rediscover the duplication when
the next branch is added.

Short of a structural fix, the practical guardrail is: any PR that adds or
removes a branch should `grep -n` for every existing occurrence of the
current branch-city list in `seed_content.py` before merging, since
`content-gate.sh` does not and cannot catch stale prose.

## Solution

### Immediate Fix
Updated both strings to `"Harare, Tynwald, Bulawayo and Midrand"` (and
`"...and Midrand, South Africa."` for the Support tip), matching the
naming already used correctly in the "Our branches" FAQ.

```bash
# apps/api/apps/content/management/commands/seed_content.py
-                        _stat("4", "Branches", "Harare, Bulawayo and Midrand", "map-pin"),
+                        _stat("4", "Branches", "Harare, Tynwald, Bulawayo and Midrand", "map-pin"),
-            ("map-pin", "Visit a branch", "Harare, Bulawayo and Midrand, South Africa."),
+            ("map-pin", "Visit a branch", "Harare, Tynwald, Bulawayo and Midrand, South Africa."),
```

### Long-term Fix
Consider deriving the home-page stat's count/detail and the Support tip
from the `branches` site setting at seed time, rather than hand-writing
city lists in multiple places — would close this duplication permanently.
Not done here; left as a follow-up.

## Prevention
- [ ] Configuration changes needed — none
- [ ] Monitoring/alerts to add — none
- [x] Documentation to update — this entry
- [ ] Code changes required — the long-term dedup fix above, deferred

## Related Issues
- PR #70 (`winston/LEC-095-tynwald-branch`), LEC-095

## References
- `apps/api/apps/content/management/commands/seed_content.py` lines 619, 1462
- `apps/storefront/src/features/content/sections/SpecRowSection.tsx`

---

**Resolved By:** Claude (Sonnet 5), with tinomupezeni
**Time to Resolution:** Same review session
