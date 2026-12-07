# Unmemoized `useT()` Caused Infinite `GET /board` Request Loop in `Whiteboard.tsx`

**Date:** 2026-12-07
**Project:** HBCA
**Environment:** Development / Pre-merge (PR #22 / PR #13 `experimental`)
**Severity:** Critical
**Status:** Resolved

## Summary
`useT()` in `frontend/src/i18n/index.ts` returned a brand-new arrow function on every render. `Whiteboard.tsx` placed `t` in the dependency array of `useCallback(load, [courseId, meetingId, t])` and placed `load` in `useEffect([load, subscribe, myUserId])`, causing every `GET /board` response to trigger a re-render, a new `t`, a new `load`, and another `GET /board` in an infinite HTTP loop.

## Symptoms
- Opening the Lesson Board tab triggers continuous `GET /api/.../board` HTTP requests and continuous WebSocket listener churn.
- On 2G school connections with up to 700 KB board payloads across 40 devices, this saturates both the client link and the backend API.

## Environment Details
- **Server/Host:** HBCA Frontend (React 19 / Vite)
- **Services Affected:** `frontend` (`Whiteboard.tsx`, `i18n/index.ts`), `backend` (`GET /board`)
- **Related Components:** `frontend/src/i18n/index.ts`, `frontend/src/components/classroom/Whiteboard.tsx`
- **Time First Observed:** 2026-12-07 (Principal Engineer code review of PR #22)

## Investigation Steps

### 1. Initial Diagnosis
Inspected `Whiteboard.tsx` effect dependencies during PR #22 review.

### 2. Root Cause Analysis
```bash
git diff origin/feat/p4-meeting-timer..origin/feat/p4-lesson-board
```
Traced `t` from `Whiteboard.tsx:67,110,123` to `frontend/src/i18n/index.ts:83`.

### 3. Key Findings
- `useT()` returned `(key, vars) => translate(locale, key, vars, reviewer)` without `useCallback`.
- `Whiteboard.tsx` had `load = useCallback(..., [courseId, meetingId, t])` and `useEffect(() => { void load(); return subscribe(...); }, [load, subscribe, myUserId])`.
- `setStrokes([...r.data.strokes].sort(...))` always creates a new array reference, guaranteeing a re-render after every fetch and closing the infinite loop.

## Root Cause
A custom hook (`useT`) returned an unstable function reference on every render, violating React hook referential-stability expectations for callers that pass `t` into `useCallback`/`useEffect` dependency arrays.

## Prevention / Rule
**Guardrail:** Every custom React hook returning a function (`useT`, `use*`) must memoize its returned callback with `useCallback` keyed only on the reactive state it closes over, enforced during code review and checked whenever a hook return value appears in a `useEffect`/`useCallback` dependency array.

Memoizing at the hook boundary fixes the footgun globally so any component using `t` inside `useCallback`/`useEffect` cannot accidentally create a render-fetch loop.

## Solution

### Immediate Fix
Memoized `useT()` in `frontend/src/i18n/index.ts` with `useCallback(..., [locale, reviewer, ver])` (where `ver` is the `useSyncExternalStore` snapshot). Committed in `0ba1b6c` on `experimental`.

### Long-term Fix
Keep `useT()` referentially stable across renders unless `locale`, `reviewer`, or the loaded catalogue version changes.

## Prevention
- [x] Code changes required (`frontend/src/i18n/index.ts` in `0ba1b6c`)
- [ ] Add unit test asserting `useT()` returns the same function reference across re-renders when locale/role are unchanged

## Related Issues
- Report: `reports/HBCA-2026-12-07-pr13-and-pr15-23-code-review.md`

## References
- `restk-solutions/hbcaClassroom` PR #22, PR #13, commit `0ba1b6c`

---

**Resolved By:** Antigravity (code review)
**Time to Resolution:** ~15 minutes
