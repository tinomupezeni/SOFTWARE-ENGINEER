# Scout API: `probe/once` treated a normal "pass had friction" outcome as a call failure

**Date:** 2026-12-23
**Project:** Frugal
**Environment:** Development
**Severity:** Medium
**Status:** Resolved

## Summary
While end-to-end testing Phase 5 step 3 (live Evidence Graph facts) through
the browser — triggering a real probe pass against `hbca.tech` with no
`--item` pinned, letting the normal rotation pick the next arsenal item —
the request came back `422` even though nothing was actually broken. The
rotated-in item had hit ordinary network friction (a timeout), which
`probe once` reports as a normal, informative `ok: false` result, not a
crash.

## Symptoms
- `POST /api/scout/probe/once?target=https%3A%2F%2Fhbca.tech` → `422
  Unprocessable Content` in the browser console, with no scope violation
  and no actual tool crash.
- Reproducible whenever rotation lands on a historically flaky item
  (nuclei-backed profiles have timed out before, per existing friction-
  signal records in `candidates/`).

## Environment Details
- **Server/Host:** local dev (`uvicorn api.main:app`)
- **Services Affected:** `api/scout.py` (`POST /probe/once`)
- **Related Components:** `cli/commands_probe.py::cmd_probe_once`
- **Time First Observed:** 2026-12-23, Phase 5 step 3 browser testing

## Investigation Steps

### 1. Initial Diagnosis
Checked the uvicorn access log for the failing request, then reproduced
directly: `uv run frugal probe once --json` and inspected whether the
process exit code matched `outcome.get("ok")`.

### 2. Root Cause Analysis
`cmd_probe_once` (`cli/commands_probe.py`) does:
```python
return 0 if outcome.get("ok") else 1
```
`outcome.ok` is `false` whenever any step in the pass reported an error —
including an ordinary timeout against a live external target, which is
expected, recoverable friction, not a bug. `api/scout.py`'s `probe_once`
route called `_call(args)` with the default `tolerate_nonzero=False`, so
`cli_bridge.run_cli` raised `CliError` on the non-zero exit, which the
route turned into a `422`.

### 3. Key Findings
- This is the exact same failure shape already fixed for `/scout/verify`
  and `/forge/upgrades/eval` in Phase 3 (see
  `FRUGAL-2026-12-23-v2-scout-forge-web-ui-pivot.md`'s Phase 3 notes) —
  a CLI subcommand encodes its *result* in the exit code, and the
  `tolerate_nonzero` fix for that class of route was never extended to
  `/probe/once`, since Phase 1–4 testing had only exercised it against
  items that happened to succeed.
- The bug was latent since Phase 1 and only surfaced now because Phase 5
  step 3's test deliberately omitted `--item` to exercise normal
  rotation (closer to real unattended use) instead of pinning a known-
  good item as earlier phases' smoke tests had done.

## Root Cause
`/probe/once` never got the same `tolerate_nonzero=True` treatment
already applied to the other routes wrapping CLI commands whose exit
code encodes a result rather than a crash.

## Prevention / Rule
**Guardrail:** Every API route wrapping a CLI subcommand must be
classified at the time it's written as either "exit code means crash"
(leave `tolerate_nonzero` at its default) or "exit code encodes a result"
(`approve`/`deploy`/`rollback`'s own 0/1 convention, `verify`'s
still-open/rejected convention, `probe once`'s `ok: false` convention) —
the second category must always pass `tolerate_nonzero=True`, and new
routes should be checked against this list before being treated as done.

This closes the gap because the three routes already fixed this way
(`verify`, `igm eval`, now `probe once`) cover every CLI command in
Frugal whose exit code is a result rather than a failure signal — the
guardrail is a closed list, not an open-ended heuristic.

## Solution

### Immediate Fix
```python
@router.post("/probe/once")
def probe_once(target: str | None = None, item: str | None = None):
    args = ["probe", "once"]
    ...
    outcome = _call(args, tolerate_nonzero=True)
    _append_probe_run(target, item, outcome)
    return outcome
```
Verified live: re-ran the same rotation-driven pass through the browser
end to end (Playwright) after the fix — zero console errors, and the
pass's `ok: false` outcome (when it occurred) came back as a normal `200`
with the real result instead of a `422`.

### Long-term Fix
None further needed — this was the last CLI-result-as-exit-code route
that hadn't been fixed yet.

## Prevention
- [x] Configuration changes needed — none
- [ ] Monitoring/alerts to add — none
- [x] Documentation to update — this entry
- [x] Code changes required — done, see Immediate Fix

## Related Issues
- `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-23-phase5-step3-live-evidence-facts.md`

## References
- `api/scout.py`
- `cli/commands_probe.py`

---

**Resolved By:** Claude (session with tinomupezeni)
**Time to Resolution:** ~10 minutes, caught during Phase 5 step 3's end-to-end browser verification.
