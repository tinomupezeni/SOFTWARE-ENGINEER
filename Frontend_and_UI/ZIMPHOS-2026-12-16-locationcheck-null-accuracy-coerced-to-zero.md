# `LocationCheck` Sends `accuracyM: 0` Instead of `null` When Browser Returns `null` Accuracy

**Date:** 2026-12-16
**Project:** ZIMPHOS
**Environment:** Development (PR #18 / `experimental`)
**Severity:** Medium
**Status:** Resolved

## Summary
In PR #18 (`frontend/src/phone/LocationCheck.tsx:27`), `onLocated()` was called with `accuracyM: Math.round(state.accuracy)` without guarding for `state.accuracy == null`. When a browser/device returns `null` for `pos.coords.accuracy`, `Math.round(null)` evaluates to `0`, causing submitted counts, handovers, and releases to report `accuracy_m: 0` (perfect 0-meter GPS precision) to the backend instead of `null` — even though line 51 of the same file already guarded `state.accuracy == null` for display.

## Symptoms
- Submitting a field capture when `pos.coords.accuracy` is `null` records `accuracy_m: 0` instead of `null` in the outbox payload, falsifying GPS precision in audit evidence.
- Display text on line 51 correctly showed "GPS accuracy unknown", contradicting the `0` sent in the API body.

## Environment Details
- **Server/Host:** Local dev / PR #18 (`winstonjthinker/Zimphos#18`)
- **Services Affected:** `frontend` (`phone` shared kit — `driver`, `shop`, `site` apps)
- **Related Components:** `frontend/src/phone/LocationCheck.tsx`, `frontend/src/utils/location.ts`
- **Time First Observed:** 2026-12-16 during PR #18 code review

## Investigation Steps

### 1. Initial Diagnosis
Checked `LocationCheck.tsx` against the earlier PR #5 fix recorded in `Project_Memory/ZIMPHOS/MAIN.md` ("`LocationCheck.tsx` rendered `Math.round(null)` as `±0 m` instead of 'unknown' GPS accuracy").

### 2. Root Cause Analysis
Line 51 kept the `state.accuracy == null` guard for UI rendering, but the new `useEffect` on line 27 calling `onLocated({ status: 'ok', point: state.point, accuracyM: Math.round(state.accuracy) })` omitted the null check despite `LocationFix.accuracyM` being typed `number | null`.

### 3. Key Findings
- `Math.round(null as unknown as number)` is `0` in JavaScript.
- `LocationFix` already supports `accuracyM: number | null` and `locationBody()` passes it straight through as `accuracy_m`.

## Root Cause
Missing null guard on `state.accuracy` in `LocationCheck.tsx:27` when constructing the `LocationFix` payload.

## Prevention / Rule
**Guardrail:** Never pass a potentially nullable `coords.accuracy` directly to `Math.round(...)` without an explicit `== null ? null : Math.round(...)` guard, and assert `accuracyM: null` in unit tests for `LocationCheck`.

This prevents JavaScript's `Math.round(null) === 0` coercion from fabricating 0-meter GPS accuracy in audit payloads.

## Solution

### Immediate Fix
Updated `frontend/src/phone/LocationCheck.tsx:27` to `accuracyM: state.accuracy == null ? null : Math.round(state.accuracy)` and added a regression test in `frontend/src/phone/reviewFixes.test.tsx`.

### Long-term Fix
Keep `accuracy` null-guarded everywhere `GeolocationCoordinates.accuracy` is read.

## Prevention
- [x] Code changes required (`frontend/src/phone/LocationCheck.tsx`)
- [x] Regression test added (`frontend/src/phone/reviewFixes.test.tsx`)

## Related Issues
- PR #18 review report: `reports/ZIMPHOS-2026-12-16-code-review-pr18.md`

## References
- `winstonjthinker/Zimphos` PR #18

---

**Resolved By:** Antigravity (PR #18 code review)
**Time to Resolution:** 10 minutes
