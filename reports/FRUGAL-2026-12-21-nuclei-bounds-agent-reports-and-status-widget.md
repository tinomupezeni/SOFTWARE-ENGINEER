# FRUGAL V1.4 — Bounded Nuclei Execution, Continuous Agent-Ready Domain Reports, and Claude-Style Status Widget

**Date:** 2026-12-21
**Project:** FRUGAL
**Type:** Feature Delivery / Refactor
**Status:** Completed

## Summary
Delivered three targeted upgrades to Frugal V1.4: (1) bounded `nuclei` execution with fast local image preflight, partial-finding flush on timeout (`rc=124`), and distinct `TIMEOUT` state that never skews latency averages; (2) continuous, domain-scoped, agent-ready Markdown security reports (`reports/<domain>/security_report.md`) auto-updated from `incident_ledger.py` and exposed via `/report` and `frugal report --security`; and (3) replaced the `(-_•)` ASCII face in Pane 1 with a crisp, Claude-Code-inspired rotating Unicode glyph widget paired with state-reactive glow and a live elapsed timer.

## Context / Trigger
Live probing against `https://hbca.tech` revealed a 60s Nuclei hang skewing telemetry, operator demand for patch-ready Markdown reports that coding agents (Claude Code, Cursor, Codex) can consume directly, and preference for a cleaner, high-craft animated status widget over an ASCII face.

## Scope
**Included:**
- `sandbox/runner.py` + `tools/docker_runner.py` + `tools/nuclei/scan.py` + `arsenal/default/profiles/web-auth-surface-low-and-slow.json` + `prober/adversarial_runner.py`: local image preflight, fast angle-bounded Nuclei flags, partial stdout/finding capture on `TimeoutExpired`, container cleanup via `docker rm -f`, and structured `TIMEOUT` telemetry.
- `config.py` + `reporter/security_report.py` + `prober/adversarial_runner.py` + `cli/main.py` + `cli/commands_core.py` + `cli/tui/commands.py`: configurable `REPORT_DIR`, `REPORT_AUTO_WRITE`, `REPORT_UPDATE_MODE` (`on_finding` | `on_pass`), CLI flags (`--report-dir`, `--no-auto-report`, `--report-update-mode`, `frugal report --security/--domain/--snapshot`), TUI `/report` slash command, and rule-deduplicated agent-ready Markdown output.
- `cli/tui/textual_state.py` + `cli/tui/textual_app.py`: Claude-style `CLAUDE_GLYPHS` (`· ✢ ✳ ✶ ✻ ✽`) widget with state-shifted accent colors (`probe`/`igm`/`alert`/`idle`), compact 2-line phase + live elapsed timer readout, and distinct amber `TIMEOUT` tool rendering.
- `tests/test_security_report_and_nuclei.py` + `tests/test_textual_tui.py`.

**Excluded:**
- Pulling `projectdiscovery/nuclei:latest` onto the workstation (left explicit for the operator via `docker pull projectdiscovery/nuclei:latest`).

## Method
1. Diagnosed the 60s hang by checking local Docker images and tracing `tools/nuclei/scan.py` + `sandbox/runner.py` timeout handling.
2. Designed `reporter/security_report.py` with a remediation knowledge base covering HSTS, CSP, sensitive endpoint exposure (including SPA catch-all nuance), CORS, X-Frame-Options, X-Content-Type-Options, and a structured fallback — grouping repeated routes under one `(vuln_class, status)` section while listing every incident ID and affected path cleanly.
3. Verified all 3 upgrades both via unit/Textual `Pilot` tests and live passes against `https://hbca.tech`.

## Decisions & Findings
- **Group detailed findings by `(vuln_class, status)` while preserving per-incident rows in the Prioritized Patch Queue:** Keeps the queue 1:1 with `incident_ledger.py` for exact tracking while preventing N repeated `missing_hsts` routes from bloating the remediation spec.
- **Sanitize multi-line HTTP body evidence snippets to single-line inline code:** Caught during live inspection of `reports/hbca.tech/security_report.md` where HTML `<!doctype html>\n<html...` broke inline Markdown backticks; collapsed whitespace cleanly.

## Changes Made
Committed to `/home/shadowe/Projects/Frugal` on `main` (`cdabf71`, 14 files, `+1076/-85`).

## Verification
- `.venv/bin/python -m pytest tests/test_security_report_and_nuclei.py tests/test_textual_tui.py tests/test_scope_and_sandbox.py tests/test_adversarial_runner.py tests/test_btop_tui.py tests/test_cli.py -q`: **39 passed in 9.92s**.
- `python3 -m pytest tests/test_security_report_and_nuclei.py tests/test_textual_tui.py tests/test_btop_tui.py -q`: **19 passed, 4 skipped in 0.89s**.
- Live `web-auth-surface-low-and-slow` pass against `https://hbca.tech`: completed in **`0.357s`** (down from 60.062s timeout hang), zero latency skew.
- Live TUI verification (`o` × 2): Claude-style glyphs cycled across all 6 symbols (`['·', '✢', '✳', '✶', '✻', '✽']`), zero `(-_•)` references, and `reports/hbca.tech/security_report.md` (`8,630` bytes) auto-generated and verified via `./frugal report --security --domain hbca.tech`.

## Follow-ups / Deferred
- Optional: pull `projectdiscovery/nuclei:latest` when ready to run live Nuclei template sweeps against authorized targets.

## References
- Commit: `/home/shadowe/Projects/Frugal` `main` `cdabf71`
- Bug entry: `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-21-nuclei-60s-timeout-and-unbounded-sweep.md`

---

**Completed By:** Antigravity
**Duration:** ~20 minutes
