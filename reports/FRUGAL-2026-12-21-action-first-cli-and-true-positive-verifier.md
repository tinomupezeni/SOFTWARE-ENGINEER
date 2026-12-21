# FRUGAL — Action-First CLI Workflow & Soft-404 True-Positive Verifier

- **Date:** 2026-12-21
- **Project:** FRUGAL (`/home/shadowe/Projects/Frugal`, commit `20cd49a` on `main`)
- **Type:** Engineering Initiative Report

## 1. Context / Trigger
Live runs against `https://hbca.tech` (a Vite/React SPA returning `200 OK` HTML for all unknown routes) surfaced two high-friction UX problems:
1. Sensitive-path probes (`/.env`, `/.git/HEAD`, `/swagger.json`, `/admin`) reported critical/medium exposures when the server simply returned the SPA fallback HTML shell (`soft-404`), and `missing_hsts` created separate ledger rows per route.
2. Launching Frugal dropped operators directly into a noisy TUI cockpit and surfaced `UPGRADE_REQUEST-*` IGM chatter during routine scans instead of answering: *"What is actually broken, is it real, and how do I fix and verify it?"*

## 2. Scope
- True-positive verification (`prober/verifier.py`) with soft-404 baseline capture, structural content verification, and immediate secret redaction, mirrored into `arsenal/default/probes/http_endpoint_enum.py`.
- Incident ledger deduplication (`reporter/incident_ledger.py`) by `(target, rule_id, severity)` with merged `affected_paths` and single-incident verification transitions.
- Agent-ready Markdown security report (`reporter/security_report.py`) with prioritized patch queue (`ID`, `Severity`, `Rule`, `Affected Paths`, `Status`), redacted evidence, and `frugal verify <INC-id>` commands.
- Action-first CLI (`cli/main.py`, `cli/commands_scan.py`, `cli/commands_verify.py`, `cli/commands_core.py`, `cli/commands_probe.py`): `frugal scan <url>`, `frugal verify <id>|--all`, `frugal report <url>`, `frugal tui`, and explicit `frugal igm status|eval`.

## 3. Method
1. Added stdlib-only `prober/verifier.py`:
   - `capture_soft404_baseline()` probes `/<uuid4>-frugal-check` once per target to record status, `Content-Type`, length, and normalized SHA-256 hash.
   - `verify_sensitive_path()` downgrades soft-404 matches to `FALSE_POSITIVE (matches soft-404 baseline)` and requires structural signatures (`KEY=VALUE` for `.env`, `ref:`/40-hex SHA for `.git/HEAD`, valid OpenAPI/Swagger JSON keys for `/swagger.json`, distinct non-SPA surface for `/admin`) before marking `CONFIRMED`.
   - `redact_secrets()` strips `.env` values, Authorization/Cookie headers, Bearer/JWT/API tokens, and JSON secret fields prior to persistence or display.
   - `verify_single_incident()` re-runs strictly the single rule for a recorded incident.
2. Refactored `reporter/incident_ledger.py` `compute_fingerprint` and `_compact_records` to deduplicate by `(target_origin, vuln_class, severity)` with `affected_paths: list[str]`, plus `get_incident` and `update_incident_verification`.
3. Wired top-level `frugal scan <url>` (`--all`, `--json`), `frugal verify <id>` / `--all`, `frugal report <url>` (`--json`), `frugal tui`, and `frugal igm status|eval`, keeping IGM completely silent in default scan/verify flows.

## 4. Decisions & Findings
- **Short-body length guard:** Initial length-similarity tolerance (`max(64, 5%)`) falsely matched distinct short HTML pages (`30B` vs `43B`). Tightened length fallback to require `baseline.body_length >= 256` (and `>= 512` for root SPA comparison), using exact normalized hash match for short pages.
- **Backward compatibility preserved:** Existing `--tools` codebase/self-audit scans (`test_tools_and_scan.py`) and non-TTY zero-arg REPL tests (`test_cli.py`, `test_repl_session.py`) continue passing unchanged.

## 5. Changes Made
- Created: `prober/verifier.py`, `cli/commands_verify.py`, `tests/test_cli_workflow_and_verifier.py`
- Updated: `reporter/incident_ledger.py`, `reporter/security_report.py`, `arsenal/default/probes/http_endpoint_enum.py`, `prober/adversarial_runner.py`, `cli/commands_scan.py`, `cli/commands_core.py`, `cli/commands_probe.py`, `cli/main.py`, `tests/test_adversarial_runner.py`, `tests/test_security_report_and_nuclei.py`

## 6. Verification
- **Unit tests:** `51 passed in 19.64s` across 11 core test modules (`test_cli_workflow_and_verifier.py`, `test_incident_ledger.py`, `test_adversarial_runner.py`, `test_cli.py`, `test_cli_target_incidents.py`, `test_repl_session.py`, `test_tools_and_scan.py`, `test_security_report_and_nuclei.py`, `test_probe_loop_and_cli.py`, `test_textual_tui.py`, `test_ai_interpreter.py`).
- **Live target (`https://hbca.tech`):**
  - `frugal scan https://hbca.tech` captured baseline `HTTP 200 (text/html, 1896B)`, reported **2 CONFIRMED** deduplicated incidents (`missing_csp` and 1 single `missing_hsts` covering `/, /robots.txt, /health, /api, /admin, /swagger.json`), suppressed **4 FALSE_POSITIVE** soft-404s (`/.env`, `/.git/HEAD`, `/swagger.json`, `/admin`, visible via `--all`), and emitted zero IGM noise.
  - `frugal verify INC-7f047df10f70` re-tested only `missing_hsts`, returned `STILL OPEN` (`rc=1`), and refreshed `reports/hbca.tech/security_report.md`.
  - `frugal report https://hbca.tech --json` and `frugal igm status` verified clean JSON/explicit IGM outputs.

## 7. Follow-ups
- Note: any long-running pre-pivot `frugal` TUI process still open in another terminal will keep writing old-format entries to `reports/` until restarted (`q` then `frugal tui`).
