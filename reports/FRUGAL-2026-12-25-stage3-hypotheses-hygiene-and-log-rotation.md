# FRUGAL — Stage 3 Hypotheses Round Trip, Hygiene Pass, and JSONL Log Rotation

**Date:** 2026-12-25
**Project:** FRUGAL
**Type:** Feature Implementation & Hygiene
**Status:** Completed

## Summary
Completed the remaining link in Frugal v2 Scout's 4-stage pipeline by wiring Stage 3 (`Hypotheses`) end-to-end through the existing local CLI agent bridge (`ai/agent_bridge.py`) with strict grounding validation and fail-closed dispatch back into Stage 1's live Coordinator. In the same pass, cleaned up untracked runtime noise and root images, eliminated all 4 `oxlint` React Compiler warnings, quarantined Docker-spawning tests behind `@pytest.mark.docker`, and added cross-process-safe size-based rotation for `tool_events.jsonl` and `probe_runs.jsonl` with an inode-aware WebSocket tailer.

## Context / Trigger
After inspecting the Frugal codebase at HEAD `3765f60`, the user requested three discrete items:
1. Wire Stage 3 (`HypothesesView.tsx` + backend generate/dispatch round trip).
2. Run a quick hygiene pass (root images & `.gitignore`, 4 `oxlint` warnings, quarantine Docker-spawning pytest tests).
3. Add log rotation for `probe_runs.jsonl` and `tool_events.jsonl` before running long sessions against live targets.

## Scope
Included:
- `ai/hypotheses.py` (context packet builder, system prompt, JSON extraction/validation, JSON store helpers).
- `api/scout.py` (`GET /api/scout/hypotheses`, `POST /api/scout/hypotheses/generate`, `POST /api/scout/hypotheses/{id}/run` with fail-closed scope checks).
- `web/src/views/HypothesesView.tsx`, `web/src/App.tsx`, `web/src/views/CockpitView.tsx`, `web/src/lib/api.ts`, `web/src/lib/types.ts`.
- Hygiene fixes: `Docs/assets/`, `.gitignore`, `pyproject.toml`, Docker markers on 3 test modules, bounded polling in `tests/test_textual_tui.py`, and 4 React Compiler fixes (`useEvents.ts`, `RunBar.tsx`, `ToolTerminal.tsx`, `EvidenceView.tsx`).
- `reporter/jsonl_log.py` + rotation wiring in `config.py`, `cli/commands_probe.py`, `api/scout.py`, and inode-tracking binary `_TailState` in `api/events.py`.
- `tests/test_hypotheses_and_rotation.py` covering all new backend/rotation behavior.

Excluded:
- Continuous `frugal probe start` live telemetry streaming (not requested).
- PostgreSQL-backed separation of duties (standing future milestone).
- Adding `httpx` as a new test dependency (route handlers were unit-tested directly with mocked dependencies instead).

## Method
- Grounded all new code in existing repository seams (`ai/agent_bridge.py`, `arsenal/registry.py::list_arsenal`, `scope.py::validate_target`, `api/cli_bridge.py::run_cli_killable`) instead of introducing new abstractions or API keys.
- Used strict schema validation on LLM output so unknown `item_id`s or ungrounded entries are dropped before persistence or dispatch, and re-verified `scope.py` fail-closed at dispatch time against stored `probe_spec` values.
- Hardened JSONL rotation with both per-path thread locks and `fcntl.flock` on a sibling `.lock` file, paired with binary byte-offset + inode tracking in `api/events.py` so WebSocket tails never stall across rotation.

## Decisions & Findings
- **Default-arg binding catch:** `scope.validate_target` binds `scope_path=config.SCOPE_FILE` at import time; `api/scout.py::_validate_hypothesis_target_fail_closed` now passes `scope_path=config.SCOPE_FILE` explicitly so runtime config overrides always take effect.
- **Arsenal API name:** `arsenal/registry.py` exposes `list_arsenal(...)` (not `list_arsenal_items`). Caught immediately by the new pytest suite.
- **Stray container cleanup:** Removed one leftover `Created` `frugal-sbx-*` container (`5fd45dea1e35`) from earlier canceled test runs.
- **Docker test quarantine:** 6 tests across `test_iem_hardening.py` (3), `test_orchestrator_feedback.py` (2), and `test_upgrade_igm_iem.py` (1) spawn real Docker sandbox containers and are now marked `@pytest.mark.docker` and deselected by default via `pyproject.toml`.
- **Fast suite health:** The remaining 97 tests (excluding the 6 `@pytest.mark.docker` tests) run cleanly with slowest individual test at 4.79s (Textual TUI pilot); replacing fixed `0.45s` sleeps in `test_textual_tui.py` eliminated its timing flake.

## Changes Made
Committed on `main` in `/home/shadowe/Projects/Frugal` (`738c9a4`):
- New: `ai/hypotheses.py`, `reporter/jsonl_log.py`, `tests/test_hypotheses_and_rotation.py`, `Docs/assets/*` (moved from repo root).
- Modified: `.gitignore`, `config.py`, `pyproject.toml`, `cli/commands_probe.py`, `api/events.py`, `api/scout.py`, `tests/test_iem_hardening.py`, `tests/test_orchestrator_feedback.py`, `tests/test_upgrade_igm_iem.py`, `tests/test_textual_tui.py`, `web/src/App.tsx`, `web/src/components/RunBar.tsx`, `web/src/components/ToolTerminal.tsx`, `web/src/lib/api.ts`, `web/src/lib/types.ts`, `web/src/lib/useEvents.ts`, `web/src/views/CockpitView.tsx`, `web/src/views/EvidenceView.tsx`, `web/src/views/HypothesesView.tsx`.

## Verification
- `pytest -q` (fast suite): 95/95 existing tests passed (6 `@pytest.mark.docker` deselected, slowest call 4.79s); the 2 failures in the initial run of new `tests/test_hypotheses_and_rotation.py` were fixed and re-verified (`5 passed in 0.92s`).
- `pytest --collect-only -m docker -q`: `6/103 tests collected (97 deselected)`.
- `cd web && npm run lint && npm run build`: `oxlint` reported `0 warnings and 0 errors`; `tsc -b && vite build` succeeded cleanly in `1.02s`.
- `git status -s` in Frugal: clean working tree after commit `738c9a4`.

## Follow-ups / Deferred
- Exercise `POST /api/scout/hypotheses/generate` and `Dispatch to Coordinator` interactively against a live running API server + target once the user starts a Scout session.
- Consider adding `httpx` to the `dev` extra if full FastAPI `TestClient` integration tests are wanted later.
- Re-run `pytest -m docker` whenever modifying `sandbox/runner.py`, `iem/`, or `orchestrator/run_cycle.py`.

## References
- Commit: `/home/shadowe/Projects/Frugal` `738c9a4`
- Prior reports: `FRUGAL-2026-12-23-v2-scout-forge-web-ui-pivot.md`, `FRUGAL-2026-12-23-phase4-forge-web-ui.md`
- Project memory: `Project_Memory/FRUGAL/MAIN.md`

---

**Completed By:** Antigravity (Gemini)
**Duration:** ~15 minutes
