# FAULTLINE — Memory Index

**Last updated:** 2026-12-22
**Project repo:** `/home/shadowe/Projects/fuzzy` (CLI binary: `faultline`)
**One-line what-it-is:** Local-first, zero-account, single-binary Go API testing and stateful fuzzing tool with an interactive Bubble Tea TUI, deterministic shrunk reproducers, concurrency/idempotency race probes, and future VS Code/MCP interfaces.

Read this file first, every session, before touching the codebase. It should be enough to understand what the project is and why it's built the way it is without reading source. If something here is stale or wrong, fix it in the same session you notice — don't leave it for later.

## What this project is
`faultline` bridges fast local IDE/CLI API clients (Bruno, Hurl, REST Client) and deep contract-aware fuzzers (Schemathesis, CATS, RESTler) in a single static Go binary (`CGO_ENABLED=0`). It targets a sub-20-second local feedback loop (`analyze` → `smoke` → Wave 1–4 `fuzz`/`race` → shrink/cluster/redact `triage` → one-key red→green `replay`) with non-negotiable operational safety guardrails enforced in code by default.

## Current state
- **Stage:** Gate 1–3 Design & Requirements complete (`2026-12-22`); **pre-implementation** (no Go source code scaffolded yet, repo not yet git-initialized).
- **Approved scope:** Full v0.1–v0.3 specification authored; **v0.1** strictly scoped to `analyze`, `smoke`, Wave 1 contract/boundary `fuzz`, `replay`, streaming ANSI CLI + JSON, and interactive Bubble Tea `--tui`, plus safety guardrails and universal secret redaction.
- **Planning mode:** In-repo Markdown only (`docs/planning/roadmap-and-backlog.md`, `risk-register.md`) — ProjectFlow tracker deliberately skipped per owner preference.
- **Next step:** Human sign-off on Gate 1–3 docs, then execute `T-001` (Go module init, CLI skeleton, and Day-1 tooling gate).

## Map
- `architecture/system-architecture.md` — 5-stage pipeline, Event Bus decoupling, Go package layout, and security trust boundaries.
- `decisions/standing-decisions.md` — **Why** `faultline` chose Go single binary, `libopenapi` + Arazzo 1.0/1.1, Bubble Tea `--tui` in v0.1, hard-coded safety/redaction guardrails, stdio sidecar/MCP, and local HTTP proxy over eBPF (mirrors repo ADRs 0001–0006).

## Known gaps / don't trust this for
- Exact Go module import paths and pinned dependency versions (`pb33f/libopenapi`, `libopenapi-validator`, `charmbracelet/bubbletea`) are not yet verified against `go get` — will be validated in `T-001`.
- No code, tests, or CI workflows exist yet; all architecture paths in `system-architecture.md` represent the approved target layout, not existing files.

## Related
- Repo canonical docs: `/home/shadowe/Projects/fuzzy/README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `.stride.md`, `docs/requirements/PRD.md`, `docs/requirements/SRS.md`
- Reports: `SOFTWARE-ENGINEER/reports/FAULTLINE-2026-12-22-gate1-to-3-design-and-requirements.md`
- Bug/issue log entries: none yet (prefix `FAULTLINE-`)
