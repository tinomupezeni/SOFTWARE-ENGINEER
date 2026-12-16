# Multi-Role Workspace Redirect Misroutes `/growers/new` to Non-Registration Workspace

**Date:** 2026-12-16
**Project:** PROBITAS
**Environment:** Development (PR #41 / `experimental`)
**Severity:** Medium
**Status:** Resolved

## Summary
In PR #41 (Slice 29/30 role workspaces, ADR-0012), `workspaceAddress()` redirected flat or cross-workspace URLs by matching only the first path segment against `workspace.nav`. For a multi-role user holding `APPROVER + MANAGEMENT` (or `FINANCE + MANAGEMENT`) who opened `/growers/new` or `/clerk/growers/new`, it matched `approver` (or `finance`) first because they have `"growers"` in `nav`, redirecting to `/approver/growers/new` which `RequireScreen` (`screen="grower-registration"`) blocked with `<NoAccess />` instead of routing to `/management/growers/new`.

## Symptoms
- A user holding `APPROVER + MANAGEMENT` or `FINANCE + MANAGEMENT` navigating to `/growers/new`, `/clerk/growers/new`, or `/clerk/growers/:id/register` is redirected to `/approver/growers/new` (or `/finance/growers/new`) and shown "You don't have access to this page."
- Navigating directly to `/management/growers/new` works as expected.

## Environment Details
- **Server/Host:** Local dev / PR #41 (`restk-solutions/ProbitasCo#41`)
- **Services Affected:** `frontend/web` (`shell` feature)
- **Related Components:** `frontend/web/src/features/shell/workspace.ts`, `frontend/web/src/app/routes.tsx`, `backend/apps/bff/screens/shell.py`
- **Time First Observed:** 2026-12-16 during PR #41 code review

## Investigation Steps

### 1. Initial Diagnosis
Cross-checked `routes.tsx` (`grower-registration` screen key on `growers/new` and `growers/:id/register`) against `workspace.ts::workspaceAddress()` and `shell.py::WORKSPACES` ordering (`CLERK`, `APPROVER`, `FINANCE`, `MANAGEMENT`, `ADMIN`, `SUPPLIER`).

### 2. Root Cause Analysis
`workspaceAddress()` computed:
```ts
const segment = rest.split("/")[1] ?? "";
const key = SUB_SCREENS[segment] ?? segment;
const home = shell.workspaces.find((w) => w.nav.some((item) => item.key === key));
```
Two issues combined:
1. It mapped paths only by the first segment (`growers`), ignoring nested routes (`growers/new`, `growers/:id/register`) that belong to `EXTRA_SCREENS` (`grower-registration`).
2. It checked `w.nav` instead of `w.screens`, even though ADR-0012 defines `w.screens` as the authoritative access table and `grower-registration` is intentionally absent from `w.nav`.

### 3. Key Findings
- `WORKSPACES` orders `APPROVER` and `FINANCE` ahead of `MANAGEMENT`.
- Both `APPROVER` and `FINANCE` have `"growers"` in `nav` but NOT `"grower-registration"` in `screens`.
- `MANAGEMENT` has `"grower-registration"` in `screens`.

## Root Cause
`workspaceAddress()` resolved target workspaces using first-segment matching against `w.nav` rather than resolving the screen key and checking `w.screens`.

## Prevention / Rule
**Guardrail:** Workspace redirect resolution (`workspaceAddress`) must always resolve the same screen key that `RequireScreen` checks and test membership against `workspace.screens` (the single server-owned screen table from ADR-0012), never `workspace.nav`.

This ensures redirects can never land a user on a workspace whose `RequireScreen` guard immediately rejects the route when another held workspace allows it.

## Solution

### Immediate Fix
Added `screenFor(rest)` in `frontend/web/src/features/shell/workspace.ts` to map `/growers/new` and `/growers/:id/register` to `"grower-registration"`, and updated `workspaceAddress()` to match against `w.screens` (falling back to `w.nav` keys only if `screens` is absent). Added a regression test in `frontend/web/src/app/App.test.tsx`. Committed on `experimental` as `519df91`.

### Long-term Fix
If additional `EXTRA_SCREENS` nested paths are added in `routes.tsx`, keep `screenFor()` (or a shared route-to-screen matcher) in sync.

## Prevention
- [x] Code changes required (`519df91`)
- [x] Regression test added (`App.test.tsx`)

## Related Issues
- PR #41 review report: `reports/PROBITAS-2026-12-16-pr41-slices-29-33-code-review.md`

## References
- `restk-solutions/ProbitasCo` PR #41, commit `519df91`

---

**Resolved By:** Antigravity (PR #41 code review)
**Time to Resolution:** 15 minutes
