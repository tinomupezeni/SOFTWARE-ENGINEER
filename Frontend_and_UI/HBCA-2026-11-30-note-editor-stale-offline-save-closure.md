# Note editor's offline-reconnect save used a stale closure, could silently drop edits

**Date:** 2026-11-30
**Project:** HBCA (hbcaClassroom)
**Environment:** Development (found in PR review, not yet in production)
**Severity:** High
**Status:** Resolved (fix shipped in PR #14 against `experimental`, targeting PR #13)

## Summary
`NoteEditor.tsx`'s "back online, send what waited" effect (Notes 2.0 offline
support, NT8) registered a `window.addEventListener('online', retry)` where
`retry` closed over `save.mutate` from the render in which the effect last
ran — i.e. the render where `offline` flipped to `true`. If the student kept
typing while offline (the entire point of the feature) and then reconnected,
`retry()` could fire a mutation built from an older `title`/`body` snapshot,
silently submitting stale content as if it were the latest save — and the
success handler then cleared the local draft that held the real, newer
edits, destroying them.

## Symptoms
Not observed in production — found via a multi-agent code review of
hbcaClassroom PR #13 before merge, a pass specifically asked to check React
hook-correctness in the new offline-notes feature.

## Environment Details
- **Server/Host:** N/A — caught in review, pre-merge.
- **Services Affected:** `frontend/src/pages/NoteEditor.tsx`.
- **Related Components:** Notes 2.0 offline draft support (NT8), the
  save mutation, `writeDraft`/`clearDraft` local-draft helpers.
- **Time First Observed:** 2026-11-30, during PR #13 review.

## Investigation Steps

### 1. Initial Diagnosis
A review agent read the effect alongside its own
`// eslint-disable-next-line react-hooks/exhaustive-deps` comment, which
suppressed the lint rule without explaining why the omitted dependency was
safe — a red flag per this repo's convention that a disable without
justification is usually hiding a real bug rather than documenting an
intentional one.

### 2. Root Cause Analysis
```tsx
useEffect(() => {
  if (!offline) return
  const retry = () => save.mutate()
  window.addEventListener('online', retry)
  return () => window.removeEventListener('online', retry)
  // eslint-disable-next-line react-hooks/exhaustive-deps
}, [offline])
```
The effect's dependency array is `[offline]`, so `retry` is only rebuilt
when `offline` changes — not on every `title`/`body` keystroke. The
listener installed at that moment stays wired to whatever `save.mutate`
closed over at that time for the rest of the offline period.

### 3. Key Findings
- The draft-safety-net (`writeDraft`) softens but doesn't prevent the
  problem: the success handler (`onSuccess`) clears the draft, so once the
  stale save "succeeds," the newer local copy is gone too.
- The fix needed to avoid re-registering the DOM listener on every
  keystroke (which the naive fix of adding `title`/`body` to the deps array
  would do) while still always calling the *current* save.

## Root Cause
A `useEffect` dependency array was narrower than the values its closure
actually captured, a classic stale-closure bug, compounded by the fact
that this one has a data-loss consequence (a destroyed local draft) rather
than just a UI glitch.

## Prevention / Rule
**Guardrail:** any `eslint-disable-next-line react-hooks/exhaustive-deps`
added to this codebase must carry a one-line comment explaining *why* the
omitted dependency is safe to omit (e.g. "dep is a ref, not state" or
"dep is a stable id that doesn't change for the component's lifetime").
A bare disable with no justification should be treated as a lint-review
finding requiring a human explanation before merge, not waved through.

This closes the gap because the stale-closure pattern here is only
possible *because* the disable comment hid the dependency warning that
would otherwise have flagged `save` (and transitively `title`/`body`) as
missing from the array.

## Solution

### Immediate Fix
Replaced the direct `save.mutate` closure with a ref (`saveRef`) updated
on every render, so the `online` listener always calls the latest `save`
regardless of when it was registered — removing the need for the
dependency-array suppression entirely. Fixed in PR #14
(`fix/pr13-review-findings` → `experimental`).

### Long-term Fix
Already closed by the fix above.

## Prevention
- [x] Code changes required (PR #14)
- [ ] Add/verify a regression test that edits typed after going offline
      survive a reconnect (not yet confirmed to exist)
- [ ] Documentation to update — none needed

## Related Issues
- Found alongside [[HBCA-2026-11-30-ws-rate-limit-bypass-malformed-frames]]
  and [[HBCA-2026-11-30-booking-n-plus-one-and-missing-indexes]] in the
  same PR #13 review pass. A related, lower-severity finding in the same
  file (restoring note history didn't update the three-way-merge baseline
  version) was fixed in the same commit — see the report below for detail.
- Report: `reports/HBCA-2026-11-30-pr13-learning-commons-multi-agent-review.md`

## References
- hbcaClassroom PR #13: https://github.com/restk-solutions/hbcaClassroom/pull/13
- Fix PR #14: https://github.com/restk-solutions/hbcaClassroom/pull/14

---

**Resolved By:** Claude (multi-agent PR review, react-reviewer pass)
**Time to Resolution:** Same session as discovery
