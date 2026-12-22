# FAULTLINE — Memory Index

**Last updated:** 2026-12-22
**Project repo:** `/home/shadowe/Projects/fuzzy` (CLI binary: `faultline`, Go module `github.com/faultline-dev/faultline`)
**One-line what-it-is:** Local-first, zero-account, single-binary Go API testing and stateful fuzzing tool with an interactive Bubble Tea TUI, deterministic shrunk reproducers, concurrency/idempotency race probes, and future VS Code/MCP interfaces.

Read this file first, every session, before touching the codebase. It should be enough to understand what the project is and why it's built the way it is without reading source. If something here is stale or wrong, fix it in the same session you notice — don't leave it for later.

## What this project is
`faultline` bridges fast local IDE/CLI API clients (Bruno, Hurl, REST Client) and deep contract-aware fuzzers (Schemathesis, CATS, RESTler) in a single static Go binary (`CGO_ENABLED=0`). It targets a sub-20-second local feedback loop (`analyze` → `smoke` → Wave 1–4 `fuzz`/`race` → shrink/cluster/redact `triage` → one-key red→green `replay`) with non-negotiable operational safety guardrails enforced in code by default.

## Current state
- **Stage:** **v0.1 + Wave 2 implemented & verified** (`2026-12-22`; uncommitted in `/home/shadowe/Projects/fuzzy`, git initialized on `main`).
- **What's built and verified (`faultline 0.1.0`):**
  - Single static Go binary (`CGO_ENABLED=0`) using `pb33f/libopenapi v0.46.0`, `pb33f/libopenapi-validator v0.17.1`, `charmbracelet/bubbletea v1.3.11`, and `lipgloss v1.1.1`.
  - Commands: `analyze`, `smoke`, `fuzz` (Wave 1 contract/boundary + **Wave 2 stateful Arazzo 1.0/1.1 chaining with LIFO `DELETE` teardown GC**, `--waves 1,2`, `--arazzo`, `--arazzo-out`, `--no-cleanup`, `--tui`, `--json`, `--json-stream`, `--overlay`, `--seed`), `replay` (including **`--stateful`** producer refresh), `version`.
  - Cross-cutting safety: post-DNS IP verification inside `internal/httpclient` `DialContext`, cloud-metadata IP block (`169.254.169.254`), 5-hop redirect guard, unconditional production block on Fuzz/Race waves, and centralized `internal/redact.Vault` + POSIX-safe `curl` escaping.
  - Verification: `go vet ./...` clean; all **20/20 packages** pass `go test -race -cover ./...` including E2E `BDD-01`..`BDD-07`, Wave 2 stateful chaining + `--stateful` replay E2E, and the 20-endpoint sub-20s benchmark.
- **Next planned v0.2 slices:** Wave 3 concurrency/idempotency `race` bursts, Wave 4 opt-in multi-identity BOLA/injection, CI `--baseline`/`--changedSince`, SARIF/JUnit/HAR/Overlay exports.

## Map
- `architecture/system-architecture.md` — 5-stage pipeline, Event Bus decoupling, Go package layout, and security trust boundaries.
- `decisions/standing-decisions.md` — **Why** `faultline` chose Go single binary, `libopenapi` + Arazzo 1.0/1.1, Bubble Tea `--tui` in v0.1, hard-coded safety/redaction guardrails, stdio sidecar/MCP, and local HTTP proxy over eBPF (mirrors repo ADRs 0001–0006).

## Known gaps / don't trust this for
- `golangci-lint` and `govulncheck` are not installed on this workstation PATH (recorded honestly in `README.md` and the v0.1 report); CI should install and gate on both.
- `github.com/pb33f/libopenapi v0.46.0` uses `github.com/pb33f/go-yaml` (`*yaml.Node`), NOT `go.yaml.in/yaml/v4` or `gopkg.in/yaml.v3` for high-level `Schema.Example`/`Enum`/`Const` nodes.
- `github.com/charmbracelet/bubbletea v1.3.11` and `lipgloss v1.1.1` carry Go module deprecation notices pointing toward `charm.land/bubbletea/v2` and `lipgloss/v2` — evaluate v2 migration cleanly before v0.2/v0.3 if desired.
- Per-package statement coverage is currently 50%–91.5% across core packages (several below the 85% `EngineerApproach.md` target); add branch/edge tests before cutting a public `v0.1.0` tag.

## Related
- Repo canonical docs: `/home/shadowe/Projects/fuzzy/README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `.stride.md`, `docs/requirements/PRD.md`, `docs/requirements/SRS.md`
- Reports:
  - `SOFTWARE-ENGINEER/reports/FAULTLINE-2026-12-22-gate1-to-3-design-and-requirements.md`
  - `SOFTWARE-ENGINEER/reports/FAULTLINE-2026-12-22-v01-single-binary-core-and-tui.md`
  - `SOFTWARE-ENGINEER/reports/FAULTLINE-2026-12-22-wave2-stateful-arazzo-and-teardown.md`
- Bug/issue log entries: none yet (prefix `FAULTLINE-`)
