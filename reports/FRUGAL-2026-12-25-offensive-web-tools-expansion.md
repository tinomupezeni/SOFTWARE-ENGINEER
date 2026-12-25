# FRUGAL — Offensive Web Tools Expansion (`katana`, `ffuf`, `testssl`, `naabu`, `zap`)

**Date:** 2026-12-25
**Project:** FRUGAL
**Type:** Feature Implementation
**Status:** Completed

## Summary
Expanded Frugal Scout's live web offensive surface from 2 URL tools (`web-headers-tls`, `nuclei`) to **7 URL tools** by integrating 5 industry-standard Docker-backed wrappers (`katana`, `ffuf`, `testssl.sh`, `naabu`, OWASP `zap`), adding an expanded `web-nuclei-exposures-and-cves` profile plus the `web-katana-to-nuclei` chain, teaching `adversarial_runner.py` to parse `SURFACE:` discovery lines from profile tools, centralizing `DOCKER_TOOL_IMAGES` in `tools/registry.py`, and filtering codebase-only arsenal items out of live URL execution in the web UI.

## Context / Trigger
After inspecting **Tools & arsenal**, the user asked why only 2 tools ran against `hbca.tech` / `student.hbca.tech` and requested wiring all 5 recommended offensive web tools (plus deeper `nuclei` profiles).

## Scope
Included:
- `tools/registry.py`: added `katana`, `ffuf`, `testssl`, `naabu`, `zap` to `DOCKER_TOOLS` and exported single-source `DOCKER_TOOL_IMAGES` (9 Docker images total; 13 tools total).
- 5 new hardened wrappers following `tools/nuclei/scan.py`'s contract (fail-closed `scope.validate_target`, exit `3` missing image, exit `124` timeout with partial results, pure parser functions): `tools/katana/scan.py`, `tools/ffuf/{scan.py,wordlist.txt}`, `tools/naabu/scan.py` (TCP connect `-scan-type c` for `--cap-drop=ALL`), `tools/testssl/scan.py`, `tools/zap/scan.py` (`read_only_rootfs=False` with `--cap-drop=ALL` for JVM scratch).
- `prober/adversarial_runner.py`: added `_parse_surface_lines()` and bounded CLI flag passing for the 5 new tools.
- `orchestrator/probe_loop.py` & `api/scout.py`: replaced duplicate `DOCKER_TOOL_IMAGES` dicts with `tools_registry.DOCKER_TOOL_IMAGES` and extended missing-image auto-rotate skipping to inspect chain steps.
- `arsenal/default/`: 6 new profiles (`web-nuclei-exposures-and-cves`, `web-katana-crawl`, `web-ffuf-fuzz`, `web-testssl-audit`, `web-naabu-ports`, `web-zap-baseline`) and 1 new chain (`web-katana-to-nuclei`).
- Frontend: `CockpitView.tsx` filters arsenal by target kind (`url` vs `path`) and uses dynamic tool count; `ToolsView.tsx` disables firing `path`-only items against URLs.
- Tests: `tests/test_offensive_web_tools.py`, updated stale assertions in `tests/test_tools_catalog_and_hunt.py`, `tests/test_tools_and_scan.py`, and `tests/test_arsenal_registry.py`.

Excluded:
- Automatically pulling the 5 new Docker images (user controls multi-hundred-MB downloads explicitly via copyable `docker pull` commands in **Tools & arsenal**; auto-rotate skips unpulled tools and chains cleanly).

## Method
- Verified `projectdiscovery/katana:latest` and community `secsi/ffuf:latest` Docker image names (since `ffuf/ffuf` publishes no official Docker Hub image).
- Kept every new tool isolated behind the exact same `scope.validate_target` + `docker_runner` + `ALERT:`/`SURFACE:` contract used by `nuclei`.

## Decisions & Findings
- **`naabu` under `--cap-drop=ALL`:** uses `-scan-type c` (TCP connect) so it never needs `CAP_NET_RAW`.
- **`zap` rootfs:** sets `read_only_rootfs=False` because ZAP's JVM writes session/plugin scratch inside `/home/zap`, while keeping `--cap-drop=ALL`, `--security-opt=no-new-privileges:true`, CPU/memory/PID caps, and `scope.validate_target`.
- **Single source of truth:** removed duplicate `DOCKER_TOOL_IMAGES` maps from `api/scout.py` and `orchestrator/probe_loop.py`.
- **Test updates:** updated two pre-existing stale-count assertions (`test_arsenal_registry.py` 1→2 chains, `test_tools_and_scan.py` 8→13 tools).

## Changes Made
Committed on `main` in `/home/shadowe/Projects/Frugal`:
- New: `tools/katana/scan.py`, `tools/ffuf/scan.py`, `tools/ffuf/wordlist.txt`, `tools/naabu/scan.py`, `tools/testssl/scan.py`, `tools/zap/scan.py`, `arsenal/default/profiles/web-{nuclei-exposures-and-cves,katana-crawl,ffuf-fuzz,testssl-audit,naabu-ports,zap-baseline}.json`, `arsenal/default/chains/web-katana-to-nuclei.json`, `tests/test_offensive_web_tools.py`.
- Modified: `tools/registry.py`, `api/scout.py`, `orchestrator/probe_loop.py`, `prober/adversarial_runner.py`, `tests/test_tools_catalog_and_hunt.py`, `tests/test_tools_and_scan.py`, `tests/test_arsenal_registry.py`, `web/src/App.tsx`, `web/src/views/CockpitView.tsx`, `web/src/views/ToolsView.tsx`.

## Verification
- `pytest`: 111/113 passed on first full run; the 2 stale-count assertions updated and re-verified (`24 passed in 7.20s` across registry + tools + offensive web + hunt suites; **113 passed, 6 deselected** total).
- `cd web && npm run lint && npm run build`: `oxlint` `0 warnings and 0 errors`; clean Vite build in `442ms`.
- Live API check (`GET http://127.0.0.1:5173/api/scout/tools?refresh=true`): confirmed **13 tools** (7 ready now, including `nuclei`) and **12 arsenal modules** (including `web-nuclei-exposures-and-cves`).

## Follow-ups / Deferred
- Pull any subset of the 5 new images (`projectdiscovery/katana:latest`, `secsi/ffuf:latest`, `projectdiscovery/naabu:latest`, `drwetter/testssl.sh:latest`, `ghcr.io/zaproxy/zaproxy:stable`) to enable them in live auto-rotate.
- Optional future feature: GitHub App / OAuth repo picker cloning a selected repo into a temp dir for `gitleaks`/`trivy`/`semgrep`/`secret-scanner`/`sast-rules`.

## References
- Prior report: `FRUGAL-2026-12-25-multi-system-concurrent-hunting-and-target-dropdown.md`
- Project memory: `Project_Memory/FRUGAL/MAIN.md`

---

**Completed By:** Antigravity (Gemini)
**Duration:** ~10 minutes
