# Bank Statement Import Stays Enabled Against a Stale, Unmatched Preview

**Date:** 2026-12-12
**Project:** ChemgleeERP
**Environment:** Development (pre-merge code review, PR #9)
**Severity:** Medium
**Status:** Resolved

## Summary
In `ImportModal` (`frontend/src/modules/accounting/pages/BankPage.tsx`), the Import button is enabled once `preview.data.problems.length === 0`, but `preview.data` (from `usePreviewStatement`, a bare `useMutation`) is never invalidated when the user subsequently edits the file, column mapping, or opening/closing balance. A statement could be imported against a preview that no longer matches what's actually being submitted.

## Symptoms
- User clicks "Check", it passes with no problems; user then edits the closing balance or swaps which column is debit/credit without re-checking.
- Import stays enabled regardless, because the stale `preview.data` from the earlier input is still considered valid.

## Environment Details
- **Related Components:** `frontend/src/modules/accounting/pages/BankPage.tsx` (`ImportModal`), `frontend/src/modules/accounting/api/treasuryApi.ts` (`usePreviewStatement`)
- **Time First Observed:** 2026-12-12, during `/code-review high` of PR #9

## Investigation Steps

### 1. Initial Diagnosis
Traced the Import button's `disabled` expression back to `preview.data`, then checked whether anything resets it on input change — nothing does; `usePreviewStatement` is a plain `useMutation` with no `reset()` wired to the form's `onChange` handlers.

### 2. Root Cause Analysis
The modal's `body()` (file text, opening/closing balance, column mapping) can change freely after a successful "Check" without any effect clearing `preview.data`, since React Query mutations only reset explicitly.

## Root Cause
No mechanism ties the validity of `preview.data` to the exact inputs it was computed from; the UI trusted "has a preview, no problems" instead of "has a preview *for these exact inputs*, no problems".

## Prevention / Rule
**Guardrail:** Any "Check, then act" UI flow must gate the action on a fingerprint match between the inputs that produced the last successful check and the inputs about to be submitted — never on "a check exists and passed" alone.

## Solution

### Immediate Fix
Track the input fingerprint at check time and compare it to the current inputs before allowing Import:
```tsx
const [checkedFor, setCheckedFor] = useState<string | null>(null);
const stale = checkedFor !== JSON.stringify(body());
...
<Button onClick={() => { const b = body(); preview.mutate(b, { onSuccess: () => setCheckedFor(JSON.stringify(b)) }); }} ...>Check</Button>
<Button variant="primary" type="submit" disabled={!ready || !preview.data || stale || preview.data.problems.length > 0} ...>Import</Button>
```

### Long-term Fix
No automated UI test exists for this flow yet; verified by `npm run typecheck`, `npm run lint`, `npm run build` all passing. A Playwright/RTL test for "editing inputs after Check disables Import" would be a good follow-up.

## Prevention
- [x] Code changes applied
- [ ] UI regression test (follow-up, not yet added)

## Related Issues
- Reviewed and fixed as part of PR #9 (`ChemgleeERP` `experimental`, commit `c5414db`).

## References
- `ChemgleeERP` commit `c5414db` (`experimental`, merged to `main` via PR #9)

---

**Resolved By:** Claude Sonnet 5 (code review + fix)
**Time to Resolution:** ~10 minutes
