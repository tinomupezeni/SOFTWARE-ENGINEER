# FRUGAL — Scout Cyber Tools Catalog & Continuous White-Hat Hunt Mode

**Date:** 2026-12-25
**Project:** FRUGAL
**Type:** Feature Implementation
**Status:** Completed

## Summary
Added two capabilities to Frugal v2 Scout based on direct operator feedback after launching the web UI locally: (1) a dedicated **Tools & arsenal** catalog surfacing all 8 registered security tools (with live Docker image readiness and copyable `docker pull` hints) plus all 5 executable offensive arsenal modules with 1-click Coordinator dispatch, and (2) **Continuous White-Hat Hunt Mode** (`api/hunt.py`) driving rotating, scope-locked, circuit-breaker-aware probe passes in the background with live countdowns, Stop/Kill Switch integration, and breaker reset controls.

## Context / Trigger
While reviewing the live local web UI (`http://127.0.0.1:5173`), the user noted two gaps:
1. No view listing all cyber tools at Frugal Scout's disposal.
2. Scout only exposed a single-shot "Run pass" button rather than continuous rotating offensive probing against an authorized target.

## Scope
Included:
- Backend: `api/cli_bridge.py::is_pass_running()`, `api/hunt.py` (`HuntController`), and new `api/scout.py` routes (`GET /api/scout/tools`, `GET /api/scout/hunt/status`, `POST /api/scout/hunt/start`, `POST /api/scout/hunt/stop`, `POST /api/scout/probe/reset-breaker`) plus 409 overlap guards on `probe/once` and `hypotheses/{id}/run`.
- Frontend: `web/src/views/ToolsView.tsx`, upgraded `web/src/components/RunBar.tsx`, `web/src/views/CockpitView.tsx` (Offensive Mission Control + Arsenal Rotation & Quick-Fire), navigation/polling wiring in `web/src/App.tsx`, and types/client helpers in `web/src/lib/types.ts` and `web/src/lib/api.ts`.
- Unit tests: `tests/test_tools_catalog_and_hunt.py`.

Excluded:
- Pulling missing Docker images (`semgrep`, `nuclei`) automatically — surfaced with copyable `docker pull` commands instead so operators control large downloads explicitly.
- Changing underlying probe/arsenal runner behavior (`orchestrator/probe_loop.py` and `prober/adversarial_runner.py` already handled angle rotation, scope clamping, and `HALF-OPEN` recovery).

## Method
- Wrapped the existing `probe once` CLI subprocess via `api/cli_bridge.py::run_cli_killable` inside a single-operator daemon controller (`HuntController`) so continuous hunts inherit the exact same scope checks, live stdout streaming, log rotation, and container-sweeping Kill Switch as single passes.
- Cached Docker daemon + image availability checks for 10s (bypassable via `?refresh=true`) so tab switches stay snappy while still reporting ground-truth readiness.

## Decisions & Findings
- **Overlap protection:** `probe/once` and `hypotheses/{id}/run` return HTTP 409 while a continuous hunt is active, and `probe/kill` delegates to `hunt.controller.stop()` when hunting so the Kill Switch always terminates both the loop and any active container.
- **Circuit-breaker integration:** When a pass trips the breaker, `HuntController` inspects `probe_loop.get_circuit_breaker_status()`. If recoverable, it enters `cooling_down` for `cooldown_remaining_s` (interruptible via Stop) before triggering Frugal's `HALF-OPEN` recovery check; if `manual_resume` / `PAUSED`, it pauses cleanly and surfaces an inline **Reset circuit breaker** control.
- **Live reload WebSocket hang:** Restarting `uvicorn --reload` with an open `/api/events` WebSocket hung on shutdown without `--timeout-graceful-shutdown`; restarting with `--timeout-graceful-shutdown 2` resolved it.
- **Real host tool readiness verified:** 6/8 tools ready (`auth-log-analyzer`, `secret-scanner`, `sast-rules`, `web-headers-tls`, `gitleaks`, `trivy`); 2 missing Docker images (`semgrep`, `nuclei`).

## Changes Made
Committed on `main` in `/home/shadowe/Projects/Frugal`:
- New: `api/hunt.py`, `web/src/views/ToolsView.tsx`, `tests/test_tools_catalog_and_hunt.py`.
- Modified: `api/cli_bridge.py`, `api/scout.py`, `web/src/App.tsx`, `web/src/components/RunBar.tsx`, `web/src/lib/api.ts`, `web/src/lib/types.ts`, `web/src/views/CockpitView.tsx`.

## Verification
- `pytest -q`: `102 passed, 6 deselected in 25.38s`.
- `cd web && npm run lint && npm run build`: `oxlint` reported `0 warnings and 0 errors`; clean Vite build in `464ms`.
- Live proxied API checks via `http://127.0.0.1:5173/api/scout/tools` and `/api/scout/hunt/status` returned live Docker (`29.10.2`), 8 tools (6 ready / 2 missing image), 5 arsenal modules, and idle hunt status.

## Follow-ups / Deferred
- Optional: pull `semgrep/semgrep:latest` and `projectdiscovery/nuclei:latest` so all 8/8 tools are ready for live hunts.
- Exercise a multi-pass continuous hunt against an authorized local/live target in the browser UI.

## References
- Prior report: `FRUGAL-2026-12-25-stage3-hypotheses-hygiene-and-log-rotation.md`
- Project memory: `Project_Memory/FRUGAL/MAIN.md`

---

**Completed By:** Antigravity (Gemini)
**Duration:** ~10 minutes
