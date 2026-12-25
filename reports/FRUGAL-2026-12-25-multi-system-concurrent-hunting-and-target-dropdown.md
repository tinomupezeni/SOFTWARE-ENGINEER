# FRUGAL — Multi-System Concurrent Hunting & Authorized Target Dropdown

**Date:** 2026-12-25
**Project:** FRUGAL
**Type:** Feature Implementation & Concurrency Hardening
**Status:** Completed

## Summary
Upgraded Frugal v2 Scout's **Offensive Mission Control** with an authorized-target `<select>` dropdown (including **All authorized systems** and custom input) and refactored the backend hunt controller, CLI kill-slot registry, incident ledger, and live Tool Lanes UI to run genuine concurrent multi-system continuous hunts with zero cross-target state collisions.

## Context / Trigger
After fixing the `scope.json` `--json` bug and adding `student.hbca.tech` alongside `hbca.tech`, the user asked to pick targets directly from the authorized allowlist dropdown and probe multiple systems simultaneously.

## Scope
Included:
- `reporter/incident_ledger.py`: cross-process `fcntl.flock` + thread lock (`_ledger_lock`) and atomic temp-file `os.replace` writes across all mutation paths (`compact_ledger`, `record_incidents`, `reconcile_mitigated`, `update_incident_verification`).
- `api/cli_bridge.py`: multi-slot `_active_procs: dict[str, Popen]` supporting per-target `slot_key` tracking and targeted `kill_active_pass(slot_key)` alongside global kill + container sweep.
- `api/hunt.py`: `HuntController` refactored for concurrent hunts (`MAX_CONCURRENT_HUNTS = 6`) with isolated `probe_state_<slug>_<hash>.json` per target, fail-closed batch validation, `all_targets` / `targets` support, per-target `stop(target)` and `reset_breaker(target)`.
- `api/scout.py`: `HuntStartRequest` extended with `targets`/`all_targets`; per-target overlap guards (`409` only for the target currently hunting); optional `?target=` on `hunt/stop` and `probe/reset-breaker`.
- Frontend: `CockpitView.tsx` (authorized target dropdown + **Active Multi-System Hunts** live list with per-target Stop/Reset), `ToolTerminal.tsx` (Tool Lanes keyed by `host::item_id` with target badge in multi-target view), `RunBar.tsx` (`HUNTING · N systems · M passes`), `App.tsx`, `lib/api.ts`, `lib/types.ts`.
- Tests: `tests/test_tools_catalog_and_hunt.py` (concurrent multi-target hunt, fail-closed batch validation, per-target overlap guard, concurrent ledger writes) + `slot_key` assertion update in `tests/test_hypotheses_and_rotation.py`.

Excluded:
- Changing `orchestrator/probe_loop.py` rotation semantics (each target already runs its own independent `probe_loop` state file).

## Method
- Eliminated shared mutable state across concurrent targets before enabling parallel execution: isolated `probe_state_<slug>_<hash>.json` per target, keyed kill slots by normalized target URL, and wrapped `incidents.jsonl` read-modify-write paths with `flock` + atomic `os.replace`.
- Validated every requested target fail-closed before spawning any thread so a partial batch can never start probing alongside an unauthorized domain.

## Decisions & Findings
- **Observed live immediately:** Once reloaded, the user launched **Hunt all 2 systems** against `https://hbca.tech` and `https://student.hbca.tech`; `GET /api/scout/hunt/status` confirmed both running concurrently (`active_count: 2`, independent pass counters).
- **Compaction verified live:** Recent `reports/probe_runs.jsonl` entries dropped from ~10,760 bytes/line down to **670–694 bytes/line** (~16× reduction) with `actual_item` and `angle` included.
- **Test catch:** One existing mock assertion in `test_hypotheses_and_rotation.py` checked `run_cli_killable` without the new `slot_key` kwarg; updated and re-verified.

## Changes Made
Committed on `main` in `/home/shadowe/Projects/Frugal`:
- Modified: `reporter/incident_ledger.py`, `api/cli_bridge.py`, `api/hunt.py`, `api/scout.py`, `tests/test_tools_catalog_and_hunt.py`, `tests/test_hypotheses_and_rotation.py`, `web/src/App.tsx`, `web/src/components/RunBar.tsx`, `web/src/components/ToolTerminal.tsx`, `web/src/lib/api.ts`, `web/src/lib/types.ts`, `web/src/views/CockpitView.tsx`.

## Verification
- `pytest -q`: 106/107 passed on first run; remaining mock assertion updated and re-verified (`5 passed in 0.90s`, total **107 passed, 6 deselected**).
- `cd web && npm run lint && npm run build`: `oxlint` `0 warnings and 0 errors`; clean Vite build in `627ms`.
- Live check on `http://127.0.0.1:5173/api/scout/hunt/status`: confirmed simultaneous active hunts on `https://hbca.tech` and `https://student.hbca.tech`.

## Follow-ups / Deferred
- Complete background `docker pull projectdiscovery/nuclei:latest` (`task-336`) and verify `nuclei` flips to `available: true` in `GET /api/scout/tools?refresh=true`.

## References
- Prior report: `FRUGAL-2026-12-25-scout-tools-catalog-and-continuous-hunt.md`
- Related bug log: `Frontend_and_UI/FRUGAL-2026-12-25-scout-ws-tool-event-refetch-storm.md`
- Project memory: `Project_Memory/FRUGAL/MAIN.md`

---

**Completed By:** Antigravity (Gemini)
**Duration:** ~8 minutes
