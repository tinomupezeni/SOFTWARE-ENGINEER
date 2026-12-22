# Faultline Wave 3 — Concurrency & Idempotency Race Burst Engine (`faultline race`)

**Date:** 2026-12-22
**Project:** FAULTLINE
**Type:** Feature Implementation (v0.2 Epic E-02.2)
**Status:** Completed (verified locally; `/home/shadowe/Projects/fuzzy` uncommitted pending user commit approval)

## Summary
Implemented **Wave 3** (`E-02.2`, PRD FR-017 & BDD-08): a barrier-synchronized concurrency & idempotency burst engine (`internal/wave3`), dedicated `faultline race` subcommand, `--waves 1,2,3` integration, burst-level 1-replay anti-flake verification (`triage.RecordRace` + `RaceEvidence`), and automatic `DELETE` teardown GC for duplicate created IDs. All 21 packages pass `go vet ./...` and `go test -race -cover ./...`.

## Context / Trigger
User instructed to proceed directly to Wave 3 after Wave 2 completion.

## Scope
- **Included:**
  - `internal/wave3`: Barrier-synchronized `N`-goroutine bursts (`--race-burst 2..50`, default `10`) releasing all requests simultaneously via `close(startCh)` across `POST`, `PUT`, `PATCH`, and `DELETE` operations.
  - Sub-mode A (`with_idempotency_key`): detects double-execution (`>=2` distinct created IDs or divergent `201 Created` bodies under identical `Idempotency-Key`), `5xx` race crashes, and simultaneous `204` double-deletes.
  - Sub-mode B (`without_idempotency_key`): detects check-then-write crashes and lock-contention `5xx` errors under concurrent identical requests.
  - 1-replay burst verification (SRS NFR-017): re-fires the synchronized burst once with a fresh `Idempotency-Key` before promoting `BLOCKING` (`CONFIRMED` vs `FLAKY`).
  - Teardown GC: tracks every created ID from Wave 3 bursts in `wave2.TeardownRegistry` for bounded exit/`SIGINT` cleanup.
  - CLI & E2E: `faultline race`, `--waves 1,2,3`, `--race-burst`, `--idempotency-header`, `RaceEvidence` persisted on findings, and E2E `BDD-08` test.
- **Excluded:**
  - Wave 4 multi-identity BOLA/auth & injection probes, CI `--baseline`/`--changedSince` (`compare`), and SARIF/JUnit/HAR/Overlay exports (remaining v0.2 epics).

## Method
Implemented `triage.RecordRace` and `internal/wave3`, verified against two live `httptest.Server` payment handlers—one with a classic non-atomic check-then-insert 15ms race window (must trigger confirmed `idempotency_double_execution`) and one properly modeling absent / in-flight (`409 Conflict`) / complete atomically (must yield zero false positives)—then wired `faultline race` and verified `BDD-08` end-to-end with `-race`.

## Decisions & Findings
- **Burst-level verification vs single-request verification:** Concurrency races cannot be reproduced by single-request shrinking/verification. Added `triage.Manager.RecordRace` so Wave 3 performs a deterministic second synchronized burst with a fresh `Idempotency-Key` to satisfy SRS NFR-017 honestly without false `FLAKY` downgrades.
- **Burst-capable guarded HTTP client:** Wave 3 instantiates a dedicated guarded `httpclient.Client` with `RateLimit = float64(burstSize * 4)` while keeping every `internal/safety` dialer/redirect/prod-block/body-cap invariant intact, preventing a low token-bucket rate limit from serializing the simultaneous barrier release.
- **Producer-seeded IDs for `PATCH`/`PUT`/`DELETE` bursts:** When a mutating endpoint consumes a resource ID from a `POST` producer in `graph.Analysis`, Wave 3 mints a real ID first so concurrent `PATCH`/`DELETE` bursts target an existing resource instead of 404ing.

## Changes Made
- Added `internal/wave3/{wave3.go,wave3_test.go}`
- Updated `internal/triage/triage.go`, `internal/ui/cli/cli.go`, `cmd/faultline/main.go`, `cmd/faultline/e2e_test.go`, `README.md`, `CLAUDE.md`.

## Verification
- `go vet ./...`: exit 0
- `go test -race -cover ./...`: **21/21 packages PASS**, zero data races:
  - `internal/wave3` (`69.8%`, `1.221s`) — verified non-atomic double-execution detection AND zero false positives on atomic 3-state handler
  - `cmd/faultline` (`61.1%`, `1.623s`) — verified `BDD-08` end-to-end via `faultline race`
- `CGO_ENABLED=0 go build ./cmd/faultline`: clean static binary (`faultline 0.1.0`).

## Follow-ups / Deferred
- Next v0.2 slice: **Wave 4** (opt-in multi-identity BOLA/IDOR + missing-auth + bounded injection probes) and **CI Gating & Exports** (`compare --baseline`, `--changedSince`, SARIF 2.1.0, JUnit XML, HAR 1.2, OpenAPI Overlay 1.0).

## References
- PRD FR-017, BDD-08; SRS NFR-006..009, NFR-017
- Project Memory: `Project_Memory/FAULTLINE/MAIN.md`

---

**Completed By:** Antigravity
**Duration:** ~1 session
