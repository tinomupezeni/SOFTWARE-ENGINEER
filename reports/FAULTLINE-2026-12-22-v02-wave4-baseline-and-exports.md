# Faultline v0.2 Completion — Wave 4 Auth/BOLA, CI Baseline Gating & Standard Exports

**Date:** 2026-12-22
**Project:** FAULTLINE
**Type:** Feature Implementation (v0.2 Epics E-02.3 & E-02.4)
**Status:** Completed (verified locally; `/home/shadowe/Projects/fuzzy` uncommitted pending user commit approval)

## Summary
Completed **v0.2 (`faultline 0.2.0`)** by implementing **Wave 4** (`internal/wave4`: missing-auth regression checks, multi-identity BOLA/IDOR cross-tenant checks, and opt-in bounded defensive input-validation probes), **CI baseline & PR scoping** (`internal/baseline`: `compare`, `--baseline`, `--write-baseline`, `--changedSince`), and **standard CI/API exporters** (`internal/export`: SARIF 2.1.0, JUnit XML, HAR 1.2, OpenAPI Overlay 1.0). All 24 packages pass `go vet ./...` and `go test -race -cover ./...`, verifying all 9 BDD acceptance scenarios (`BDD-01`–`BDD-09`).

## Context / Trigger
User instructed to finish v0.2 after Wave 3 completion.

## Scope
- **Included:**
  - `internal/config`: Added `AuthConfig.Secondary` identity support.
  - `internal/wave4`: Missing-auth checks (`FR-019`, stripped credentials on protected operations), multi-identity BOLA/IDOR (`FR-018`, Identity A creates → Identity B replays `GET`/`PATCH`/`PUT`/`DELETE`), opt-in bounded defensive input-validation probes (`--security-probes`, non-weaponized syntax/path-norm/RFC-2606 canary checks detecting 5xx/DB error leaks), 1-replay confirmation per finding, and teardown GC.
  - `internal/triage`: Added `RecordVerified(..., applyPrimaryAuth bool, ...)` so Wave 4 preserves unauthenticated or secondary-identity headers in reproducers and never re-injects Identity A's token.
  - `internal/baseline`: `baseline.json` snapshot/load/compare (`NEW`, `FIXED`, `UNCHANGED`), CI exit-1 strictly on `NEW` confirmed `BLOCKING` regressions (`BDD-09`), and `--changedSince <git-ref>` OpenAPI diff scoping with transitive upstream producer retention.
  - `internal/export`: Secret-redacted **SARIF 2.1.0** (`--sarif`), **JUnit XML** (`--junit`), **HAR 1.2** (`--har`), and **OpenAPI Overlay 1.0** (`--overlay-out`) emitters.
  - CLI & E2E: `faultline compare`, `--waves 1,2,3,4`, `--auth-secondary-bearer`/`apikey`, `--security-probes`, `--baseline`, `--write-baseline`, `--changedSince`, `--sarif`, `--junit`, `--har`, `--overlay-out`, and E2E `BDD-09`.
- **Excluded (deferred to v0.3):**
  - `faultline sidecar` + VS Code extension, `faultline mcp` stdio server, `faultline record` local HTTP proxy.

## Method
Implemented `wave4`, `baseline`, and `export` with real `httptest.Server` multi-tenant fixtures and secret-leak assertions, wired CLI flags and `compare`, ran full `-race` tests, fixed a real triage auth-header bug caught by `TestWave4DetectsMissingAuthAndBOLA`, and re-verified all 24 packages green.

## Decisions & Findings
- **Bug caught & fixed during verification:** `triage.Record` originally ran Wave 1's `oracle.Evaluate` and re-applied `PrimaryAuth` during 1-replay verification, which falsely downgraded Wave 4 `missing_authentication` findings to `FLAKY` and would overwrite Identity B's headers in BOLA `curl` reproducers. Fixed by adding `triage.Manager.RecordVerified(..., applyPrimaryAuth bool, ...)` and explicit Wave 4 unauthenticated / secondary-identity 1-replay confirmation, locked with regression assertions in `internal/wave4/wave4_test.go`.
- **Defensive-only input probes:** Wave 4 `--security-probes` uses harmless syntax/normalization/RFC-2606 canary strings (`'`, `../nonexistent-check`, `http://ssrf-canary.invalid/check`) to catch unhandled 5xx / backend error leaks rather than weaponized exploit payloads, while remaining strictly gated behind `internal/safety` host allowlists and unconditional prod blocking.

## Changes Made
- Added `internal/wave4/{wave4.go,wave4_test.go}`
- Added `internal/baseline/{baseline.go,baseline_test.go}`
- Added `internal/export/{export.go,export_test.go}`
- Updated `internal/config/config.go`, `internal/triage/triage.go`, `internal/ui/cli/cli.go`, `cmd/faultline/main.go` (bumped to `0.2.0`), `cmd/faultline/e2e_test.go`, `README.md`, `CLAUDE.md`.

## Verification
- `go vet ./...`: exit 0
- `go test -race -cover ./...`: **24/24 packages PASS**, zero data races:
  - `internal/export` (`83.3%`, `1.217s`) — verified valid SARIF 2.1.0, JUnit XML, HAR 1.2, Overlay 1.0, and zero secret leakage
  - `internal/wave4` (`59.2%`, `1.279s`) — verified missing-auth + BOLA detection, zero token leakage, and unauthenticated `curl` reproducer integrity
  - `internal/baseline` (`37.9%`, `1.442s`) — verified `NEW`/`FIXED`/`UNCHANGED` diffing
  - `cmd/faultline` (`57.1%`, `2.934s`) — verified `BDD-01`..`BDD-09` end-to-end
- `CGO_ENABLED=0 go build ./cmd/faultline`: clean static binary (`faultline 0.2.0`).

## Follow-ups / Deferred
- Next milestone: **v0.3** (`faultline sidecar` + VS Code extension, `faultline mcp` stdio server, `faultline record` unprivileged `127.0.0.1` HTTP proxy).
- Commit `/home/shadowe/Projects/fuzzy` when user requests it.

## References
- PRD FR-018..020, FR-026, FR-029..030, BDD-09; SRS NFR-011, NFR-017
- Project Memory: `Project_Memory/FAULTLINE/MAIN.md`

---

**Completed By:** Antigravity
**Duration:** ~1 session
