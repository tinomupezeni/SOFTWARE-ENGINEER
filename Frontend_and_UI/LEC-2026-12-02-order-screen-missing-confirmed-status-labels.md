# OrderScreen missing labels for the ADR-021 `confirmed` order status

**Date:** 2026-12-02
**Project:** LEC Biotec
**Environment:** Development
**Severity:** Low
**Status:** Resolved

## Summary

Earlier in the same day's work, ADR-021 added `OrderStatus.CONFIRMED` to
the backend (the status a `quote_fulfillment` order starts in). The admin
frontend's two label maps for order statuses were never updated to match,
so `apps/admin` had a type error the moment the compiler was actually asked
to check it — which a later session's unrelated type-check run surfaced.

## Symptoms

- `npx tsc --build apps/admin/tsconfig.json` failed with:
  `Property 'confirmed' is missing in type '{ pending_payment: string; paid:
  string; processing: string; dispatched: string; delivered: string;
  cancelled: string; }' but required in type 'Readonly<Record<...
  "confirmed", string>>'.`
- Not caught at the time `confirmed` was added, because that session ran
  `npm run api:verify` (backend only) and did not re-run the admin app's
  type check.

## Environment Details

- **Server/Host:** Local development only; never reached a build or
  deployment, since no frontend build/typecheck ran between the two
  sessions.
- **Services Affected:** `apps/admin` (TypeScript compilation only — no
  runtime impact, since `MOVE_LABELS[to]`/`STATUS_LABELS[status]` would
  have rendered `undefined` for a confirmed order rather than crashing).
- **Related Components:** `apps/admin/src/features/orders/OrderScreen.tsx`
  (`MOVE_LABELS`), `apps/admin/src/features/orders/format.ts`
  (`STATUS_LABELS`).
- **Time First Observed:** 2026-12-02, during the quote-request admin-inbox
  session's `npx tsc --build` pass (run because that session's own new
  screens needed type-checking).

## Investigation Steps

### 1. Initial Diagnosis

Ran a full admin-app type check as part of verifying new quote-request
screens; the compiler reported the missing `confirmed` key on an unrelated
file.

### 2. Root Cause Analysis

Traced `Move = OrderTransition["to"]` back through the regenerated OpenAPI
schema to `OrderStatus`, which now includes `confirmed` since the earlier
ADR-021 session added it to `apps/api/apps/orders/models.py`. The frontend
label maps are hand-written (not generated from the schema), so adding a
new enum value backend-side does not automatically surface a frontend gap
— only a type check against the regenerated client does.

### 3. Key Findings

- The gap existed from the moment the backend `confirmed` status was
  added and committed, not introduced by this session.
- `npm run verify` (the documented web gate) runs `vite build`, which does
  not run a project-wide `tsc --build` the way this ad-hoc check did —
  `vite build`'s esbuild-based transform does not fail on this kind of
  exhaustiveness gap the same way `tsc --build` does for a `Record<Move,
  string>` with a literal object missing a key, so the standard gate had
  not caught it either.

## Root Cause

A hand-maintained `Record<Move, string>` label map will silently go stale
whenever the server-side enum it mirrors gains a new member, unless
something re-checks it. The addition of `OrderStatus.CONFIRMED` was
verified against the backend test suite and the OpenAPI contract, but
nothing in the normal verify flow re-type-checks the admin app against the
regenerated client strictly enough to catch a missing `Record` key before
this session happened to run one.

## Prevention / Rule

**Guardrail:** none added this session — flagging for a follow-up rather
than introducing a new CI step speculatively. The concrete fix going
forward is procedural: any change to `apps/api/apps/orders/models.py`'s
`OrderStatus` (or any other `TextChoices` with a frontend label map) must
be followed by regenerating the TS client **and** running `npx tsc
--build` for every workspace that consumes it, not just `npm run verify`
(which builds via `vite build` and does not necessarily catch this class
of exhaustiveness gap). Worth revisiting as an explicit `tsc --build`
step added to `npm run verify` itself in a later session, since relying on
someone remembering to run it ad hoc is exactly how this gap lasted a
whole day.

## Solution

### Immediate Fix

Added the missing entries:
- `apps/admin/src/features/orders/OrderScreen.tsx`: `confirmed: "Confirm"`
  in `MOVE_LABELS`.
- `apps/admin/src/features/orders/format.ts`: `confirmed: "Confirmed"` in
  `STATUS_LABELS`.

### Long-term Fix

See Prevention / Rule above — add `tsc --build` across all TS workspaces
to the `verify` script itself, so this class of gap fails the gate instead
of waiting for an unrelated session to run a stricter check by hand.

## Prevention

- [ ] Configuration changes needed — consider adding `tsc --build` (all
      workspaces) to `npm run verify`.
- [ ] Monitoring/alerts to add — n/a.
- [ ] Documentation to update — n/a.
- [x] Code changes required — done (see Solution).

## Related Issues

- None prior; first time this class of gap has been logged.

## References

- `docs/decisions/ADR-021-quote-request-lifecycle.md`
- `reports/LEC-2026-12-02-quote-request-admin-inbox.md` (the session this
  was found during)

---

**Resolved By:** Claude (Sonnet 5), with tinomupezeni
**Time to Resolution:** <10 minutes
