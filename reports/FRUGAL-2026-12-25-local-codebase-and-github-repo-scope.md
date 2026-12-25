# FRUGAL — Local Codebase & GitHub Repo Authorization + Codebase Arsenal Profiles

**Date:** 2026-12-25
**Project:** FRUGAL
**Type:** Feature Implementation & Live Scan Verification
**Status:** Completed

## Summary
Added first-class **local codebase** (`allowlisted_paths`) and **GitHub repository** (`allowlisted_repos` via authenticated `gh` CLI) authorization to Frugal v2's fail-closed scope policy, CLI, API, and web UI (`Scope & target`, `Tools & arsenal`, and `1. Coordinator`), wired `gitleaks`, `trivy`, and `semgrep` into `arsenal/default/profiles/`, fixed a pre-existing `tools/trivy/scan.py` offline network bug, and verified the full path live against `/home/shadowe/Projects/HBEC`.

## Context / Trigger
Before deploying to a VPS, the user asked to run Frugal Scout against local codebases on disk (specifically `/home/shadowe/Projects/HBEC`) and wire the GitHub repo-picker workflow into **Scope & target**.

## Scope
Included:
- `scope.py`: `allowlisted_paths`, `allowlisted_repos`, root/home rejection in `validate_policy()`, and `validate_path()`.
- `cli/main.py` & `cli/commands_target.py`: `--allow-path`, `--add-path`, `--allow-repo`, `--add-repo`.
- `api/hunt.py` & `api/scout.py`: `validate_path()` enforcement for local targets, `TargetSetRequest` extensions, `GET /api/scout/codebases/local`, `GET /api/scout/github/repos`, `POST /api/scout/github/clone` (strict `owner/name` regex, shallow clone via `gh`).
- `arsenal/default/profiles/`: `repo-gitleaks-secrets.json`, `repo-trivy-vuln-misconfig.json`, `repo-semgrep-sast.json` (**15 arsenal modules total**).
- `tools/trivy/scan.py` offline fix (`network_mode="none"`, `--skip-db-update`, `--skip-java-db-update`, `--offline-scan`, `--skip-dirs`) + `image_available()` checks on `gitleaks`/`semgrep`.
- `prober/adversarial_runner.py`: raised profile timeout for `gitleaks`/`trivy`/`semgrep` up to 180s.
- Frontend: `ScopeView.tsx` (Local Codebases + GitHub Repositories panels with 1-click authorize/remove/clone), `CockpitView.tsx` (grouped Web vs Codebases dropdown), `ToolsView.tsx` (enables codebase scan buttons once a path is authorized), `App.tsx`, `lib/api.ts`, `lib/types.ts`.
- Tests: `tests/test_codebases_and_github_scope.py` + updated `tests/test_tools_catalog_and_hunt.py`.

Excluded:
- VPS deployment (`rest-vps` / `hbca-vps` SSH inspection was deferred when the user pivoted to local codebase testing).
- Modifying `tools/sast-rules/scan.py` `SKIP_DIRS` for custom venv names (logged as a follow-up finding from the live HBEC scan).

## Method
- Kept `scope.py` fail-closed: local codebase scanning requires explicit `allowlisted_paths` (except Frugal's own repo root for self-audit), and refuses `/` or the entire home directory.
- Used the existing authenticated `gh` CLI for GitHub repo listing and shallow cloning (`--depth 1`) into `reports/repos/<owner>/<name>`, keeping tokens out of Frugal's config and API.

## Decisions & Findings
- **Pre-existing Trivy bug fixed:** see `Backend_and_API/FRUGAL-2026-12-25-trivy-bridge-network-scope-blocked.md` (`network_mode="bridge"` with no `target` triggered `SCOPE BLOCKED` despite `frugal-trivy-cache` already existing locally).
- **Live HBEC scan (`repo-secret-and-sast-sweep`):** completed cleanly (`ok: True`, 1m4s) and recorded 3 deduplicated incidents:
  - `INC-459cb6455023` (`[high] generic_secret_assign`, `secret-scanner`) in `HBEC/docs/PRODUCTION_READINESS.md`.
  - `INC-1fd150115b50` (`[medium] dangerous_exec`, `sast-rules`) inside `HBEC/cleaning_venv/lib/python3.14/...`.
  - `INC-519a1ec4badb` (`[medium] dangerous_eval`, `sast-rules`) inside `HBEC/cleaning_venv/lib/python3.14/...`.
- **Follow-up noise finding:** `sast-rules` and `secret-scanner` only skip exact `.venv`/`venv` names, so custom virtualenv directories like `cleaning_venv/` get scanned.

## Changes Made
Committed on `main` in `/home/shadowe/Projects/Frugal` (`93afd3a`):
- New: `arsenal/default/profiles/repo-{gitleaks-secrets,semgrep-sast,trivy-vuln-misconfig}.json`, `tests/test_codebases_and_github_scope.py`.
- Modified: `scope.py`, `cli/main.py`, `cli/commands_target.py`, `api/hunt.py`, `api/scout.py`, `prober/adversarial_runner.py`, `tools/{gitleaks,semgrep,trivy}/scan.py`, `tests/test_tools_catalog_and_hunt.py`, `web/src/{App.tsx,lib/api.ts,lib/types.ts,views/CockpitView.tsx,views/ScopeView.tsx,views/ToolsView.tsx}`.

## Verification
- `pytest -q`: **117 passed, 6 deselected in 29.25s**.
- `cd web && npm run lint && npm run build`: `oxlint` `0 warnings and 0 errors`; clean Vite build in `341ms`.
- Live proxied API checks on `http://127.0.0.1:5173`:
  - `POST /api/scout/target` authorized `/home/shadowe/Projects/HBEC`.
  - `GET /api/scout/codebases/local`: 66 local directories discovered (`hbcaClassroom`, `HBEC`, `MARITCHO`, `ProbitasCo` authorized).
  - `GET /api/scout/github/repos`: `available: True`, 50 repos returned via `gh` CLI.
  - `GET /api/scout/tools?refresh=true`: 13 tools, 15 arsenal modules (4 `path` codebase modules).
  - `POST /api/scout/probe/once?target=/home/shadowe/Projects/HBEC&item=repo-secret-and-sast-sweep`: `ok: True`, created 3 incidents.

## Follow-ups / Deferred
- Skip `*_venv` / `venv*` (and `.ruff_cache`, `.mypy_cache`) in `tools/sast-rules/scan.py` and `tools/secret-scanner/scan.py`.
- Run `repo-gitleaks-secrets` and `repo-trivy-vuln-misconfig` against `/home/shadowe/Projects/HBEC` (both Docker images are already ready!).
- Full GitHub App installation-token provider for hosted VPS deployment.

## References
- Commit: `/home/shadowe/Projects/Frugal` `93afd3a`
- Related bug log: `Backend_and_API/FRUGAL-2026-12-25-trivy-bridge-network-scope-blocked.md`
- Project memory: `Project_Memory/FRUGAL/MAIN.md`

---

**Completed By:** Antigravity (Gemini)
**Duration:** ~10 minutes
