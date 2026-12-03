# FRUGAL — Memory Index

**Last updated:** 2026-12-03
**Project repo:** `/home/shadowe/Projects/Frugal`
**One-line what-it-is:** AI-driven cybersecurity defense system with recursive, tool-level self-improvement under strict separation of duties (Prober -> IGM -> IEM -> Human Approval -> Deploy Actor).

## What this project is
Frugal actively probes defensive security tools with attack and benign fixtures, generates candidate improvements via isolated LLM agents (IGM), evaluates them deterministically against hash-sealed benchmarks (IEM), and deploys approved upgrades only after explicit human sign-off (`ADR-005`) to gitignored `live.py` siblings (`ADR-008`). It is built stdlib-only in Python for the core pipeline and operator CLI/TUI (`./frugal`), with Docker-backed external scanners and an isolated Docker lab for Suricata and Wazuh.

## Current state
- **Core pipeline & CLI (`./frugal`):** Working end-to-end; 29/29 unit tests passing (`pytest`).
- **Native tools (4):** `auth-log-analyzer` (SSH + HBEC OTel JSONL, live routing fixed 2026-12-03), `secret-scanner`, `sast-rules`, `web-headers-tls`.
- **Docker-backed external tools (4, wired 2026-12-03):** `gitleaks` (live-verified on fixtures), `trivy` (live-verified on fixtures), `semgrep`, `nuclei`, all executed via hardened `tools/docker_runner.py` (`--cap-drop=ALL`, `--security-opt=no-new-privileges:true`, `:ro` mounts).
- **Lab IDS:** Suricata (proven) and Wazuh full stack on `mywealth-vm` (proven, with open `FINDING-002` for distributed SSH correlation gap). OpenVAS remains deferred (`ADR-007`).
- **Pending human approvals (4):** `VERDICT-f409bc2d70c1` (`PROBE-005`), `VERDICT-d9cc56896dc6` (`PROBE-SAST-002`), `VERDICT-36d9de287139` (`PROBE-SEC-002`), `VERDICT-257299880870` (`PROBE-WEB-002`).
- **Known doc drift:** Root `README.md` is from 2026-11-17 and predates the 2026-11-30 CLI/prober/tools expansion and 2026-12-03 Docker tools.

## Map
- `architecture/` — component boundaries and separation-of-duties contract (see repo `ARCHITECTURE.md` and `Docs/IGM-IEM-SPEC.md`).
- `decisions/` — standing ADRs (`ADR-001`..`ADR-008` in repo `Docs/DECISIONS_LOG.md`).
- `implementation/` — tool registry, Docker runner, and multi-CLI IGM isolation notes.

## Known gaps / don't trust this for
- `semgrep` and `nuclei` Docker wrappers have unit-tested JSON/JSONL parsers and hardened runner wiring, but their container images have not yet been pulled/exercised live on this host (unlike `gitleaks` and `trivy`, which were live-verified).
- Separation of duties is currently enforced by script boundaries and files, not PostgreSQL DB roles yet.

## Related
- Bug/issue log entries: `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-03-auth-log-analyzer-ssh-routing.md`
- Reports: `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-03-docker-tools-and-spin-test.md`
