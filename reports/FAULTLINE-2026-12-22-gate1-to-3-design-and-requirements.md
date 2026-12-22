# Faultline Gate 1–3 Design, Requirements & Planning Foundations

**Date:** 2026-12-22
**Project:** FAULTLINE
**Type:** Architecture Decision / Scope Decision
**Status:** Completed

## Summary
Translated `/home/shadowe/Projects/fuzzy/Research.md` into a complete Gate 1–3 research-to-product documentation suite for **`faultline`** following `1. SDLC.md`, `2. Project Documentation.md`, `7. Software Security Engineering.md`, `20. Development Tasks Guide.md`, and `28. Planning Development With ProjectFlow and a Coding Agent.md`. Produced Discovery/Vision, Business Case, full v0.1–v0.3 PRD with BDD acceptance criteria, SRS non-functional & safety specifications, System Architecture, STRIDE threat model, ADRs 0001–0006, Engineering Standards Manual, atomic v0.1 backlog, Risk Register, and `Project_Memory/FAULTLINE/`.

## Context / Trigger
The workspace `/home/shadowe/Projects/fuzzy` contained only `Research.md` (a late-2026 blueprint for a local-first API testing and fuzzing tool). The user requested moving from research to formal design and requirements in strict accordance with the `SOFTWARE-ENGINEER` lifecycle guides before writing application code.

## Scope
- **Included:**
  - Gate 1 Discovery (`docs/discovery/vision.md`, `docs/discovery/business-case.md`)
  - Gate 2 Requirements (`docs/requirements/PRD.md`, `docs/requirements/SRS.md` covering full v0.1–v0.3 with v0.1 strictly isolated as the first milestone)
  - Gate 3 Architecture & Security (`ARCHITECTURE.md`, `.stride.md`, `docs/architecture/adr/ADR-0001`..`0006`)
  - Gate 4 Standards & In-Repo Planning (`EngineerApproach.md`, `docs/planning/roadmap-and-backlog.md`, `docs/planning/risk-register.md`, `README.md`, `CLAUDE.md`)
  - `SOFTWARE-ENGINEER` project memory (`Project_Memory/FAULTLINE/`) and tracker list update.
- **Excluded (deliberately):**
  - Any Go source code, `go.mod` scaffolding, or `git init` in `/home/shadowe/Projects/fuzzy` (awaits Gate 1–3 human sign-off before starting `T-001`).
  - ProjectFlow tracker integration (user explicitly chose in-repo Markdown planning only).

## Method
1. Read `/home/shadowe/Projects/fuzzy/Research.md` and consulted `SOFTWARE-ENGINEER` (`index.md`, `MANIFEST.md`, `WORKING-PROCESS.md`, Guides 1, 2, 7, 20, and 28).
2. Conducted a structured alignment interview (per `WORKING-PROCESS.md` §3 and Guide 28 Step 2) to resolve four genuine product forks before drafting: CLI/product name (`faultline`), full-spec vs v0.1-only scope, v0.1 `--tui` inclusion, and in-repo Markdown vs ProjectFlow planning.
3. Verified local toolchain readiness (`go 1.26.8`, `node 22.22.1`, `git 2.53.0`).
4. Authored the complete Gate 1–3 + planning foundation set with zero duplicate sources of truth and mapped every functional/non-functional requirement to BDD scenarios and bounded atomic v0.1 tasks (`T-001`–`T-017`).

## Decisions & Findings
- **Product Identity:** Named `faultline` (CLI binary `faultline`, `SOFTWARE-ENGINEER` prefix `FAULTLINE`).
- **Scope Strategy:** Documented full v0.1–v0.3 capabilities in `PRD.md` / `SRS.md`, while bounding v0.1 strictly to `analyze`, `smoke`, Wave 1 `fuzz`, `replay`, streaming ANSI CLI + JSON, and interactive Bubble Tea `--tui`, with Wave 2–4 & CI baseline in v0.2 and VS Code sidecar / stdio MCP / local HTTP proxy recorder in v0.3.
- **Interactive TUI in v0.1 (ADR-0003):** Pulling Bubble Tea `--tui` into v0.1 enforces a clean typed Event Bus (`internal/events`) from Day 1, directly accelerating v0.3 VS Code/MCP streaming while delivering the sub-20s interactive red→green developer loop immediately.
- **Hard-Coded Security & Safety (ADR-0004, `.stride.md`):** Host allowlist validation belongs inside `net.Dialer.DialContext` (post-DNS) and `CheckRedirect` (blocking DNS rebinding, open redirects, and cloud metadata IPs `169.254.169.254`), paired with unconditional prod blocking for Fuzz/Race waves and centralized `internal/redact` wrapping all sinks.
- **Anti-Potemkin Tooling Gate (`EngineerApproach.md`):** Task `T-001` must execute `go vet`, `go test -race`, `golangci-lint`, `govulncheck`, and `CGO_ENABLED=0 go build` for real before any v0.1 feature task can close.

## Changes Made
- Created in `/home/shadowe/Projects/fuzzy` (uncommitted, repo not yet git-initialized):
  - `README.md`, `CLAUDE.md`, `ARCHITECTURE.md`, `.stride.md`, `EngineerApproach.md`
  - `docs/discovery/vision.md`, `docs/discovery/business-case.md`
  - `docs/requirements/PRD.md`, `docs/requirements/SRS.md`
  - `docs/architecture/adr/ADR-0001` through `ADR-0006`
  - `docs/planning/roadmap-and-backlog.md`, `docs/planning/risk-register.md`
- Created/updated in `/home/shadowe/Projects/SOFTWARE-ENGINEER`:
  - `Project_Memory/FAULTLINE/MAIN.md`, `architecture/system-architecture.md`, `decisions/standing-decisions.md`
  - `reports/FAULTLINE-2026-12-22-gate1-to-3-design-and-requirements.md`
  - Added `FAULTLINE` to `README.md` "Projects Tracked".

## Verification
- Verified local toolchain versions: `go1.26.8 linux/amd64`, `node v22.22.1`, `git 2.53.0`.
- Verified all cross-document links, requirement IDs (`FR-001`..`FR-038`, `NFR-001`..`NFR-023`, `BDD-01`..`BDD-09`), and task IDs (`T-001`..`T-017`) align across `PRD.md`, `SRS.md`, `ARCHITECTURE.md`, `.stride.md`, and `roadmap-and-backlog.md`.
- Note: No application code exists yet, so compile/test gates do not run until `T-001`.

## Follow-ups / Deferred
- User reviews and approves Gate 1–3 Design & Requirements package.
- Initialize Git repo in `/home/shadowe/Projects/fuzzy` when requested and begin `T-001` (Go module init, dependency pin check for `pb33f/libopenapi` + `bubbletea`, CLI skeleton, and Day-1 tooling gate).

## References
- Source research: `/home/shadowe/Projects/fuzzy/Research.md`
- Project memory: `Project_Memory/FAULTLINE/MAIN.md`
- Engineering guides applied: `1. SDLC.md`, `2. Project Documentation.md`, `5. Secure Application Configuration.md`, `7. Software Security Engineering.md`, `15. Code Integration.md`, `20. Development Tasks Guide.md`, `24. Code Review.md`, `28. Planning Development With ProjectFlow and a Coding Agent.md`

---

**Completed By:** Antigravity
**Duration:** ~1 session
