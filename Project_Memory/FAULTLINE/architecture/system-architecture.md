# FAULTLINE — System Architecture Snapshot

**Last updated:** 2026-12-22  
**Canonical source:** `/home/shadowe/Projects/fuzzy/ARCHITECTURE.md` and `.stride.md`

## Shape of the System
Single static Go binary (`CGO_ENABLED=0`) composed of a **5-stage execution pipeline** decoupled from all UI and machine interfaces via a typed pub/sub **Event Bus (`internal/events`)**:

1. **Stage 1 (`analyze`)** — `internal/spec` (`pb33f/libopenapi` + Overlay 1.0) + `internal/graph` (producer-consumer inference, topological sort, readiness score 0–100). Zero target HTTP traffic.
2. **Stage 2 (`smoke`)** — `internal/auth` + `internal/smoke`. One baseline request per reachable operation; fails fast (exit `2`) if auth fails globally (≥80% 401/403) or zero endpoints respond.
3. **Stage 3 (Wave Engine)** —
   - Wave 1 (`[v0.1]`, `internal/gen`, `internal/oracle`, `internal/wave1`): Seeded valid/boundary/negative contract fuzzing + 5 core checks.
   - Wave 2 (`[v0.2]`, `internal/arazzo`, `internal/wave2`): Stateful Arazzo 1.0/1.1 chains + exit/`SIGINT` GC teardown.
   - Wave 3 (`[v0.2]`, `internal/wave3`): Barrier-synchronized `N`-goroutine concurrency & idempotency bursts (`race`).
   - Wave 4 (`[v0.2]`, `internal/wave4`): Opt-in multi-identity BOLA/IDOR and bounded injection probes.
4. **Stage 4 (`triage`)** — `internal/shrink` (bounded ≤50 steps / ≤5s structural shrinker) + `internal/triage` (1-replay anti-flake verification, root-cause clustering, `.faultline/findings/<id>.json`, POSIX-safe `curl`).
5. **Stage 5 (`replay` / `compare`)** — `internal/replay` (red→green single-finding replay; `--stateful` in v0.2) + `internal/baseline` & `internal/export` (`--baseline`, `--changedSince`, SARIF/JUnit/HAR/Overlay in v0.2).

## Interfaces Sharing One Engine
- **v0.1:** Streaming ANSI CLI, `--json` / `--json-stream`, and interactive Bubble Tea `--tui` (`internal/ui/cli`, `internal/ui/tui`) with automatic non-TTY fallback.
- **v0.3:** Thin TypeScript VS Code extension over `faultline sidecar` (stdio JSON-RPC 2.0), local stdio MCP server (`faultline mcp`), and unprivileged `127.0.0.1`-only HTTP proxy recorder (`faultline record`).

## Non-Negotiable Cross-Cutting Boundaries
- **Guarded Transport (`internal/httpclient` + `internal/safety`):** Custom `DialContext` verifies resolved IPs post-DNS against localhost/RFC 1918/declared staging allowlist and blocks cloud metadata IPs (`169.254.169.254`); `CheckRedirect` re-validates every hop (max 5); `tier: production` unconditionally blocks Fuzz/Race waves.
- **Universal Redaction (`internal/redact`):** Single vault wraps CLI, TUI, JSON, saved findings, `curl`, exports, and MCP responses; redacts auth headers, cookies, sensitive query keys, and exact `.env` / `$$ENV_VAR` values.
- **Deterministic Exit Codes:** `0` pass, `1` verified blocking finding(s), `2` usage/spec/guardrail/pre-flight error.
