# Stale "Bulawayo" Fallback Label on Worker Location Display

**Date:** 2026-12-01
**Project:** MARITCHO
**Environment:** Development
**Severity:** Low
**Status:** Resolved

## Summary
Two web screens hard-coded `"Bulawayo"` as the fallback text shown when a
worker's `suburb` field is null, left over from when suburb coverage was
Bulawayo-only. Found while widening suburb coverage nationwide (ADR-012);
not something that could have been noticed before that change landed, since
every seeded suburb was in Bulawayo until now.

## Symptoms
- `WorkersScreen` (worker directory list) and `WorkerPublicProfileScreen`
  both render `worker.suburb ?? "Bulawayo"` — a worker from Harare, Mutare,
  or anywhere else with no suburb on file would be mislabeled "Bulawayo".

## Environment Details
- **Server/Host:** N/A (frontend-only)
- **Services Affected:** `frontend/src/features/employer/WorkersScreen.tsx`,
  `frontend/src/features/employer/WorkerPublicProfileScreen.tsx`
- **Related Components:** Worker directory, worker public profile
- **Time First Observed:** 2026-12-01, during nationwide suburb rollout (ADR-012)

## Investigation Steps

### 1. Initial Diagnosis
Grepped for `"Bulawayo"` across `frontend/src` while auditing suburb-related
code ahead of widening the reference data nationwide.

### 2. Root Cause Analysis
Both fallbacks were written during the Stage One pilot when every suburb
*was* Bulawayo, so the fallback was accurate at the time. Nothing flagged it
as stale because the assumption (all suburbs are in Bulawayo) held until the
suburb table itself was widened.

### 3. Key Findings
- `grep -rn "Bulawayo" frontend/src` surfaced exactly these two occurrences
  outside of test fixtures/comments.

## Root Cause
A city name was hard-coded as a fallback under an implicit "we only operate
in Bulawayo" assumption that stopped being true the moment the `suburbs`
table gained nationwide rows, with nothing to catch the now-stale literal.

## Prevention / Rule
**Guardrail:** none added — this is a one-off literal-string fix, not a
recurring class of bug; a lint rule against the string `"Bulawayo"` would be
overfit to this one incident. The actual guardrail is procedural: ADR-012
(and `FEATURES.md`) now records that suburb coverage is nationwide, so a
future reviewer has a reference point for "does this assume single-city
operation?" instead of re-deriving it from the code.

## Solution

### Immediate Fix
Changed both fallbacks from `"Bulawayo"` to `"Zimbabwe"`.

```bash
# frontend/src/features/employer/WorkersScreen.tsx
# frontend/src/features/employer/WorkerPublicProfileScreen.tsx
- {worker.suburb ?? "Bulawayo"}
+ {worker.suburb ?? "Zimbabwe"}
```

### Long-term Fix
None needed beyond the above; `worker.suburb` is expected to be set in the
overwhelming majority of real profiles, so the fallback is a display edge
case, not a behavior path worth more engineering.

## Prevention
- [ ] Configuration changes needed — no
- [ ] Monitoring/alerts to add — no
- [x] Documentation to update — `FEATURES.md` and ADR-012 now record
      nationwide suburb coverage as the current state
- [x] Code changes required — done (see above)

## Related Issues
- `docs/architecture/adr/012-nationwide-suburbs-from-geonames.md`
- Report: `reports/MARITCHO-2026-12-01-nationwide-suburb-coverage.md`

## References
- `frontend/src/features/employer/WorkersScreen.tsx`
- `frontend/src/features/employer/WorkerPublicProfileScreen.tsx`

---

**Resolved By:** tinomupezeni (with Claude)
**Time to Resolution:** Found and fixed in the same session as the nationwide suburb rollout.
