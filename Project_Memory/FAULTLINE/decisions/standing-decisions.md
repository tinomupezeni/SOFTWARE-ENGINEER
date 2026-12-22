# FAULTLINE — Standing Architectural Decisions

**Last updated:** 2026-12-22  
**Full ADRs:** `/home/shadowe/Projects/fuzzy/docs/architecture/adr/ADR-0001`..`0006`

These record the *why* behind settled choices so future sessions do not re-litigate or accidentally reverse them:

1. **Product name `faultline`, directory `/home/shadowe/Projects/fuzzy` (2026-12-22):** Owner chose `faultline` as the CLI binary and product name (`FAULTLINE` in `SOFTWARE-ENGINEER`) while keeping the existing workspace folder.
2. **Go single static binary over Rust/Python/Java (ADR-0001):** Zero-runtime distribution (`CGO_ENABLED=0`), native goroutines + `-race` detector for Wave 3 concurrency bursts, and superior OpenAPI 3.1/3.2 library maturity (`pb33f/libopenapi`) vs Rust's more fragmented OpenAPI 3.1 crates.
3. **`pb33f/libopenapi` + Arazzo 1.0/1.1 + Overlays over custom DSL (ADR-0002):** Avoids proprietary workflow lock-in and OpenAPI 3.1 multi-type struct breakage while remaining portable for teams migrating off archived Dredd / EOL Apiary.
4. **Interactive Bubble Tea `--tui` included in v0.1 over a shared Event Bus (ADR-0003):** Owner explicitly opted to include `--tui` in v0.1 (not defer to v0.2) to deliver the live interactive red→green developer loop on day one, decoupled cleanly via `internal/events` so CI/piped non-TTY runs degrade cleanly without ANSI corruption.
5. **Non-negotiable safety guardrails and secret redaction enforced in code (ADR-0004):** Host allowlist checked post-DNS inside `DialContext` and on every redirect, unconditional prod block on Fuzz/Race waves, and centralized redaction across all sinks—safe for autonomous AI agents by construction.
6. **Stdio-only JSON-RPC sidecar & Go MCP server (ADR-0005):** Zero listening TCP sockets for IDE/agent integrations; zero duplicated logic in TypeScript.
7. **Unprivileged local HTTP proxy over eBPF for traffic capture (ADR-0006):** Works identically across macOS, Windows, and Linux without root/`CAP_BPF`.
8. **In-repo Markdown planning only (2026-12-22):** Owner chose in-repo Markdown (`docs/planning/roadmap-and-backlog.md`, `risk-register.md`) instead of loading tasks into ProjectFlow.
