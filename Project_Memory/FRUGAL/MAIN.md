# FRUGAL — Memory Index

**Last updated:** 2026-12-21
**Project repo:** `/home/shadowe/Projects/Frugal`
**One-line what-it-is:** AI-driven cybersecurity defense system with recursive, tool-level self-improvement under strict separation of duties (Prober -> IGM -> IEM -> Human Approval -> Deploy Actor).

## What this project is
Frugal actively probes authorized targets (gated by fail-closed `scope.json`) and defensive security tools, generates candidate improvements via isolated LLM agents (IGM), evaluates them deterministically against hash-sealed benchmarks inside `--network=none` Docker sandboxes (IEM), and deploys approved upgrades only after explicit human sign-off (`ADR-005`) to gitignored `live.py` / `arsenal/live/` siblings (`ADR-008`). Core pipeline and operator UI (`./frugal` btop-style curses TUI + `--repl` interactive REPL + subcommands) are stdlib-only Python, with Docker-backed external scanners and an isolated Docker lab for Suricata and Wazuh.

## Current state
- **Global Packaged Frugal V1.4 (`uv tool` / `pipx`), High-Res Braille TUI & Resilient CB (committed 2026-12-21, `461d293` on `main`):** Installed globally via `pyproject.toml` (`frugal = cli.main:app`) + `install.sh` + `frugal doctor` (verifies Python, XDG dirs `~/.config/frugal` & `~/.local/share/frugal`, Docker, live `/sandbox/out` write under `--cap-drop=ALL --read-only --user uid:gid`, `UPG-SAFETY-001` 21/21 SHA-256 hashes, and optional `nuclei` image); `btop`-style 2×4 Braille latency graph persisted across idle/CB trips with dashed threshold & dynamic coloring; smooth Unicode block bars (`█ ▓ ▒ ░ ━ ─`); Claude-style animated status widget; execution health decoupled from CB state with `OPEN -> HALF-OPEN -> CLOSED` 30s cooldown recovery; continuous agent-ready `reports/<domain>/security_report.md`.
  - **UI surfaces (`./frugal`):** Real-time 4-pane Textual TUI (`cli/tui/textual_app.py`, `cli/tui/textual_state.py`, `cli/tui/textual_app.tcss` — rolling 60s real latency oscilloscope, indeterminate spinner for executing tools, lifecycle-driven avatar, incident ledger + live evidence footer + detail modal, 4-gate IGM pipeline + deploy/orchestrator status, scrollable `RichLog` + `e`/`/errors` traceback modal + `reports/tui_errors.log`) launched via project-local `.venv` (gitignored); automatic fallback to stdlib `curses` TUI (`./frugal --curses`, `cli/tui/app.py`), line-oriented REPL (`./frugal --repl`, `cli/repl/`), and scriptable subcommands (`status`, `target`, `incidents`, `arsenal`, `probe`, `upgrades`, `scan`, `fix`, `approve`, `deploy`, `rollback`, `providers`, `matrix`, `report`).
  - **Safety & sandbox:** Fail-closed `scope.py` (`scope.json` gitignored, `scope.example.json` tracked), `sandbox/runner.py` (`--network=none`, `--cap-drop=ALL`, `--read-only`), `benchmarks/protected/UPG-SAFETY-001-scope-and-rate-policy.json` hash-sealed in `manifest.json`.
  - **Arsenal & continuous loop:** `arsenal/registry.py` (`arsenal/default/` + gitignored `arsenal/live/`), `orchestrator/probe_loop.py`, `prober/adversarial_runner.py`, `reporter/incident_ledger.py`, `igm/generate_upgrade.py`, `scenario_harness/run_upgrade_eval.py`.
- **Native tools (4):** `auth-log-analyzer` (SSH + HBEC OTel JSONL, live routing fixed 2026-12-03), `secret-scanner`, `sast-rules`, `web-headers-tls`.
- **Docker-backed external tools (4):** `gitleaks` (live-verified), `trivy` (live-verified), `semgrep`, `nuclei`, all executed via hardened `tools/docker_runner.py`.
- **Lab IDS:** Suricata (proven) and Wazuh full stack on `mywealth-vm` (proven, with open `FINDING-002` for distributed SSH correlation gap). OpenVAS remains deferred (`ADR-007`).

## Map
- `architecture/` — component boundaries and separation-of-duties contract (see repo `ARCHITECTURE.md` and `Docs/IGM-IEM-SPEC.md`).
- `decisions/` — standing ADRs (`ADR-001`..`ADR-008` in repo `Docs/DECISIONS_LOG.md`).
- `implementation/` — tool registry, Docker runner, and multi-CLI IGM isolation notes.

## Known gaps / don't trust this for
- `semgrep` and `nuclei` Docker wrappers have unit-tested JSON/JSONL parsers and hardened runner wiring, but their container images have not yet been pulled/exercised live on this host (unlike `gitleaks` and `trivy`, which were live-verified).
- Separation of duties is currently enforced by script boundaries and files, not PostgreSQL DB roles yet.

## Related
- Bug/issue log entries: `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-03-auth-log-analyzer-ssh-routing.md`, `SOFTWARE-ENGINEER/Frontend_and_UI/FRUGAL-2026-12-21-tui-autocomplete-scrolling-and-concurrency-fixes.md`, `SOFTWARE-ENGINEER/DevOps_and_Infrastructure/FRUGAL-2026-12-21-sandbox-cap-drop-uid-permission-error.md`, `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-21-nuclei-60s-timeout-and-unbounded-sweep.md`, `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-21-cb-health-zero-and-permanent-stall.md`, `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-21-cb-infinite-cooldown-loop.md`
- Reports: `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-03-docker-tools-and-spin-test.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-21-textual-realtime-tui.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-21-live-only-tui-backend-wiring.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-21-nuclei-bounds-agent-reports-and-status-widget.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-21-braille-graph-cb-recovery-and-global-packaging.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-21-missing-image-clipboard-and-braille-graph-polish.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-21-opt-in-local-cli-ai-interpreter.md`
