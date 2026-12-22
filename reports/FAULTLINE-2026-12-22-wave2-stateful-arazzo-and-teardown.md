# Faultline Wave 2 — Stateful Arazzo 1.0/1.1 Chaining, GC Teardown & Stateful Replay

**Date:** 2026-12-22
**Project:** FAULTLINE
**Type:** Feature Implementation (v0.2 Epic E-02.1)
**Status:** Completed (verified locally; `/home/shadowe/Projects/fuzzy` uncommitted pending user commit approval)

## Summary
Implemented **Wave 2** (`E-02.1` from `docs/planning/roadmap-and-backlog.md`): OpenAPI Arazzo 1.0/1.1 workflow parsing/evaluation/synthesis (`internal/arazzo`), stateful `POST → GET → PATCH/PUT → DELETE` workflow execution with `SIGINT`-resilient best-effort LIFO `DELETE` teardown GC (`internal/wave2`), redacted prerequisite chain recording in `internal/triage`, `--stateful` producer-refresh replay in `internal/replay`, and full CLI/TUI/E2E integration. All 20 packages pass `go vet ./...` and `go test -race -cover ./...`.

## Context / Trigger
User requested proceeding directly to Wave 2 after v0.1 completion.

## Scope
- **Included:**
  - `internal/arazzo`: Arazzo 1.0/1.1 YAML parser/validator, RFC 6901 JSON pointer + header + step-output runtime expression evaluator, `successCriteria` evaluator, redacted YAML emitter, and automatic dependency-graph workflow synthesizer (`POST → GET → PATCH/PUT → DELETE`).
  - `internal/wave2`: Stateful chain executor (`onFailure: end/retry`, deferred `DELETE` ordering, Arazzo criteria + 5 contract oracles), `TeardownRegistry` tracking created `POST` IDs and running bounded 15s LIFO `DELETE` GC via `context.WithoutCancel` (skippable with `--no-cleanup`), and optional `--arazzo-out` export.
  - `internal/triage` & `internal/replay`: Backward-compatible `StatefulSteps` + `StatefulBindings` persisted on findings (redacted via `Vault`), and `faultline replay <id> --stateful` re-minting fresh IDs/ETags before replaying the failing step.
  - CLI & TUI wiring: `--waves 1,2`, `--arazzo <file>`, `--arazzo-out <file>`, `--no-cleanup`, `--stateful`, dynamic Wave header in Bubble Tea TUI, automatic stateful inline `r` replay in TUI, and CLI E2E test.
- **Excluded:**
  - Wave 3 concurrency/idempotency `race` bursts, Wave 4 BOLA/injection, CI `--baseline`/`--changedSince`, SARIF/JUnit/HAR/Overlay exports (remaining v0.2 epics).

## Method
Built `internal/arazzo` first with round-trip YAML and runtime expression unit tests, added backward-compatible prerequisite chain storage to `triage` and stateful refresh to `replay`, implemented `internal/wave2` with a stateful in-memory CRUD `httptest.Server` fixture verifying crash discovery + deferred `DELETE` + `SIGINT` orphan cleanup + `--stateful` RED→GREEN replay, then wired CLI/TUI and verified with `go vet`, `go test -race`, and static build.

## Decisions & Findings
- **GC Teardown on `SIGINT` (`context.WithoutCancel`):** When a user cancels a long Wave 2 run via `Ctrl+C`, the main run context is already cancelled; `TeardownRegistry.Cleanup` wraps `context.WithoutCancel(parent)` with a bounded 15s timeout (SRS NFR-009) so orphaned `POST` resources are still cleaned up cleanly unless `--no-cleanup` is set.
- **Avoid double-deleting resources:** If a workflow's own deferred `DELETE` step already returns `2xx` for a tracked resource URL, `MarkDeleted` removes it from the GC queue automatically.
- **TUI inline replay automatically uses `--stateful`:** When pressing `r` on a Wave 2 finding inside `--tui`, `ReplayFn` automatically enables `Stateful: len(f.StatefulSteps) > 0` so expired/deleted IDs are transparently re-minted.

## Changes Made
- Added `internal/arazzo/{arazzo.go,eval.go,arazzo_test.go}`
- Added `internal/wave2/{teardown.go,wave2.go,wave2_test.go}`
- Updated `internal/triage/triage.go`, `internal/replay/replay.go`, `internal/ui/cli/cli.go`, `internal/ui/tui/tui.go`, `cmd/faultline/main.go`, `cmd/faultline/e2e_test.go`, `README.md`, `CLAUDE.md`.

## Verification
- `go vet ./...`: exit 0
- `go test -race -cover ./...`: **20/20 packages PASS**, zero races:
  - `internal/arazzo` (59.2%, 1.199s)
  - `internal/wave2` (77.7%, 1.088s) — verifies `POST→GET→PATCH→DELETE` stateful crash detection, deferred `DELETE`, `SIGINT` orphan GC, Arazzo export, and `--stateful` replay RED→GREEN
  - `cmd/faultline` (59.9%, 1.513s) — verifies CLI `--waves 2 --arazzo-out` + `faultline replay F-001 --stateful` E2E
- `CGO_ENABLED=0 go build ./cmd/faultline`: clean static binary (`faultline 0.1.0`).

## Follow-ups / Deferred
- Next v0.2 slice: **Wave 3** (`internal/wave3`, `faultline race` — barrier-synchronized concurrency & idempotency double-submit bursts).

## References
- PRD FR-014..016, FR-028; SRS NFR-008, NFR-009
- Project Memory: `Project_Memory/FAULTLINE/MAIN.md`

---

**Completed By:** Antigravity
**Duration:** ~1 session
