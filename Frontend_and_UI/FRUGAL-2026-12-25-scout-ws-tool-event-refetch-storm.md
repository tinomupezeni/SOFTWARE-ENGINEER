# Scout UI WebSocket `tool_event` triggers subprocess refetch storm + `probe_runs.jsonl` bloat

**Date:** 2026-12-25
**Project:** FRUGAL
**Environment:** Development
**Severity:** Medium
**Status:** Resolved

## Summary
Monitoring a live continuous hunt on `https://student.hbca.tech` surfaced four operational issues:
1. `web/src/App.tsx` called `setLastIncident(ev)` on every WebSocket frame — including every `tool_stdout`, `health`, and `log` `tool_event` — causing `GET /api/scout/incidents?status=open` and `GET /api/scout/hypotheses` to fire ~35× in 4 minutes (each spawning a `frugal` CLI subprocess).
2. `reports/probe_runs.jsonl` persisted the entire `outcome.state` object (all 50 `audit_events` + 60 `recent_latencies`) on every pass (~10 KB/line, 107 KB for 10 lines).
3. Pass History in `CockpitView.tsx` only displayed `r.item`, hiding which arsenal item and angle actually ran during auto-rotate mode (`r.item` is `null`).
4. Live auto-rotate repeatedly fired `web-auth-surface-low-and-slow` even when `projectdiscovery/nuclei:latest` was not pulled locally, wasting 25% of hunt passes.

## Symptoms
- High background API/subprocess activity during active hunts (35× `GET /api/scout/incidents` + 35× `GET /api/scout/hypotheses` in last 200 uvicorn log lines).
- `probe_runs.jsonl` growing ~10× faster than necessary.
- Pass History rows showed only the target URL with no tool or angle during auto-rotate.
- Every 4th hunt pass failed in ~220ms with `nuclei MISSING_IMAGE`.

## Environment Details
- **Server/Host:** Local dev (`127.0.0.1:8787` uvicorn + `127.0.0.1:5173` Vite)
- **Services Affected:** `web/src/App.tsx`, `web/src/views/CockpitView.tsx`, `api/scout.py`, `api/hunt.py`, `reporter/jsonl_log.py`, `orchestrator/probe_loop.py`
- **Time First Observed:** 2026-12-25 (live hunt on `https://student.hbca.tech`)

## Investigation Steps

### 1. Initial Diagnosis
Inspected live `uvicorn` logs, `reports/tool_events.jsonl`, `reports/probe_runs.jsonl`, and `GET /api/scout/hunt/status` during an active continuous hunt on `https://student.hbca.tech`.

### 2. Root Cause Analysis
- `App.tsx::handleEvent` unconditionally called `setLastIncident(ev)` before checking `ev.type`, and the badge-refresh `useEffect` depended on `lastIncident`.
- `api/scout.py::_append_probe_run` and `api/hunt.py::_append_run` wrote raw `outcome` dicts verbatim to `probe_runs.jsonl`.
- `CockpitView.tsx` only rendered `r.item`, ignoring `r.outcome.result.item_id` and `r.outcome.angle.angle_name`.
- `orchestrator/probe_loop.py::run_probe_pass` included unpulled Docker-backed arsenal items in the live auto-rotate pool.

### 3. Key Findings
- Separating `tool_event` handling with an early return eliminates the entire per-line REST/subprocess storm.
- `compact_probe_outcome()` strips `audit_events` and `recent_latencies` while keeping compact pass counts, `actual_item`, and `angle`.
- Filtering out unpulled Docker images when `item_id is None and executor is None` keeps live auto-rotate productive while preserving unit-test determinism.

## Root Cause
Conflating high-frequency streaming `tool_event` frames with low-frequency state-change events (`incident` / `probe_run`) in a single React state slot (`lastIncident`), combined with uncompacted CLI outcome logging and un-filtered Docker tool rotation.

## Prevention / Rule
**Guardrail:** Regression unit tests `test_compact_probe_outcome_strips_bloat_and_preserves_summary` and `test_auto_rotate_skips_unpulled_docker_images` in `tests/test_tools_catalog_and_hunt.py` enforce compacted `probe_runs.jsonl` records and missing-image skipping during live auto-rotate; `App.tsx::handleEvent` explicitly returns early for `tool_event` frames so they never mutate `lastIncident`.

## Solution

### Immediate Fix
- Updated `web/src/App.tsx::handleEvent` to return early after appending `tool_event` frames.
- Added `reporter/jsonl_log.py::compact_probe_outcome()` and wired it into both `api/scout.py::_append_probe_run` and `api/hunt.py::_append_run` with top-level `actual_item` and `angle`.
- Updated `web/src/lib/types.ts` and `web/src/views/CockpitView.tsx` to display actual rotated item and angle in Pass History.
- Updated `orchestrator/probe_loop.py::run_probe_pass` to skip unpulled Docker-backed arsenal items during live auto-rotate (`item_id is None and executor is None`).
- Pulled `projectdiscovery/nuclei:latest` so `web-auth-surface-low-and-slow` executes real nuclei templates.

### Long-term Fix
Keep high-frequency streaming telemetry isolated from REST-refetch triggers in React state.

## Prevention
- [x] Code changes applied across frontend, API, reporter, and orchestrator
- [x] Regression tests added in `tests/test_tools_catalog_and_hunt.py`

## Related Issues
- `reports/FRUGAL-2026-12-25-scout-tools-catalog-and-continuous-hunt.md`

## References
- Files: `web/src/App.tsx`, `web/src/views/CockpitView.tsx`, `web/src/lib/types.ts`, `reporter/jsonl_log.py`, `api/scout.py`, `api/hunt.py`, `orchestrator/probe_loop.py`, `tests/test_tools_catalog_and_hunt.py`

---

**Resolved By:** Antigravity (Gemini)
**Time to Resolution:** ~5 minutes
