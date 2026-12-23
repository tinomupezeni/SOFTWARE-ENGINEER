# Scout API: `GET /probe/status` passed through the CLI's nested `state` wrapper, breaking every flat-field consumer

**Date:** 2026-12-23
**Project:** Frugal
**Environment:** Development
**Severity:** Medium
**Status:** Resolved

## Summary
Building a new persistent "Run Bar" component for the Phase 5 Scout
pipeline reskin, side-by-side with the existing Coordinator (formerly
Cockpit) panel, surfaced that both had been silently showing `—` for
`pass_count`, `circuit_open`, and `last_target` since Phase 1 — while the
same data was visibly correct a few rows down in "Pass history." Putting
two views of the same status next to each other on one screen is what
made the inconsistency visible; neither view alone looked obviously wrong.

## Symptoms
- `CockpitView`'s "Circuit breaker" / "Passes run" / "Last target" /
  "Last pass" tiles all showed `closed` (a `?? ` fallback default) or `—`
  regardless of real pipeline activity.
- The new `RunBar` showed "0 passes run" and "scope locked" with no
  target name, while `ProbeStatus.last_target` was in fact set.
- No console or network errors — the request succeeded with `200` and a
  non-empty body.

## Environment Details
- **Server/Host:** local dev (`uvicorn api.main:app`)
- **Services Affected:** `api/scout.py` (`GET /probe/status`), `web/src/views/CockpitView.tsx`, `web/src/components/RunBar.tsx`
- **Related Components:** `web/src/lib/types.ts::ProbeStatus`
- **Time First Observed:** 2026-12-23, Phase 5 pipeline-reskin screenshot review

## Investigation Steps

### 1. Initial Diagnosis
Curled the route directly to compare the raw JSON against the frontend
`ProbeStatus` TypeScript interface the views read from.

### 2. Root Cause Analysis
`frugal probe status --json` (the CLI command the route passes straight
through) returns:
```json
{"state": {"pass_count": 1248, "circuit_open": false, "last_target": "https://hbca.tech", ...}, "open_upgrade_requests": [...]}
```
But `GET /api/scout/probe/status` just returned `_call(["probe",
"status"])` unmodified — the real fields live one level deeper, under
`state`, not at the top level the `ProbeStatus` type and every view
assumed.

### 3. Key Findings
- This has been wrong since Phase 1 — `ProbeStatus` and `CockpitView`
  were both written assuming a flat shape that never matched what the
  CLI actually returns, and it went unnoticed because `status?.field ??
  "—"` degrades gracefully to a placeholder instead of erroring.
- `probeRuns()` (a *different* endpoint, `GET /scout/probe/runs`, backed
  by the API's own `probe_runs.jsonl`, not this CLI command) has no such
  wrapper, which is why "Pass history" was correct the whole time and
  masked the bug — the two panels drew from different data sources that
  happened to agree on the *fact* of recent activity while disagreeing
  on the aggregate counts.

## Root Cause
The API route passed through the CLI's own JSON shape unexamined,
without checking it against what the frontend type it was meant to
satisfy actually expected.

## Prevention / Rule
**Guardrail:** Any new API route wrapping a CLI JSON command must be
diffed against its own declared response type (or curled and eyeballed
field-by-field) before the frontend is built against it — a silently
wrong shape with graceful fallbacks (`?? "—"`) produces no error at any
layer, so nothing short of this check catches it.

This closes the gap because the specific failure mode — "every call
succeeds, every type checks, and the UI just quietly shows placeholders"
— only surfaces when the actual field names are compared, not when
build/typecheck/manual click-through alone are used to verify a route.

## Solution

### Immediate Fix
`api/scout.py`'s `probe_status()` now flattens the CLI's `state` wrapper
before returning:
```python
@router.get("/probe/status")
def probe_status():
    raw = _call(["probe", "status"])
    state = raw.get("state", {}) if isinstance(raw, dict) else {}
    return {**state, "open_upgrade_requests": raw.get("open_upgrade_requests", [])}
```
Verified live: `GET /api/scout/probe/status` now returns `pass_count`,
`circuit_open`, `last_target`, etc. at the top level; re-screenshot
confirmed both `CockpitView` and the new `RunBar` display the real
`1248` pass count and `https://hbca.tech` target consistently.

### Long-term Fix
None further needed — this was the one place this shape was consumed.

## Prevention
- [x] Configuration changes needed — none
- [ ] Monitoring/alerts to add — none
- [x] Documentation to update — this entry
- [x] Code changes required — done, see Immediate Fix

## Related Issues
- `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-23-phase5-scout-pipeline-reskin.md`

## References
- `api/scout.py`
- `web/src/components/RunBar.tsx`
- `web/src/views/CockpitView.tsx`

---

**Resolved By:** Claude (session with tinomupezeni)
**Time to Resolution:** ~15 minutes, caught by the new Run Bar surfacing a disagreement an existing panel had masked for two phases.
