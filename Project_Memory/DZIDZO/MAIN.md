# DZIDZO — Memory Index

**Last updated:** 2026-12-02
**Project repo:** `/home/shadowe/Projects/Rural HBEC`
**One-line what-it-is:** Offline-first, low-bandwidth ZIMSEC Language & Literature PWA and lean FastAPI sync backend for rural Zimbabwean teachers and students (e.g., Renzva Primary & Ruwangwe Secondary in Nyanga; Chegutu District).

Read this file first, every session, before touching the codebase.

## What this project is
Dzidzo is a standalone rural-first education companion grounded in Peter Tembo's MELDT research (*Digital marginalisation and Teacher agency*) and real ZIMSEC materials (*A Practical Approach to English Book 3*, *ZIMSEC Shona Emerald Key 4007*). Unlike HBEC (which is cloud-hosted, student-first, and requires live internet + LLM streaming), Dzidzo assumes **zero PCs, zero tablets, intermittent 2G/3G, one teacher smartphone in class, and shared student smartphones at home**. Curriculum is compiled into tiny (<5 KB gzipped) offline Topic Packs stored in IndexedDB, paired with a single idempotent batch `/api/v1/sync` endpoint.

## Current state
- **2026-12-02:** MVP v0.1 foundation built and verified locally:
  - `PRD.md`, `ARCHITECTURE.md`, `README.md` written at repo root.
  - 10 canonical starter Topic Packs in `content/packs/` (4 Form 3 English Book 3 chapters, 1 Primary Grade 6–7 English pack, 3 O-Level Shona 4007 past-paper packs, 2 Teacher Agency Micro-PD packs) + self-hosted `Plus Jakarta Sans` & `Inter` offline fonts.
- **Deployed & live on `hbca-vps` (`209.209.42.142`):**
  - Path: `~/projects/dzidzo` (`dzidzo-postgres`, `dzidzo-backend`, `dzidzo-web` — all 3 healthy).
  - Public URL: `http://209.209.42.142:8085` (externally verified: `/`, `/health/ready`, `/api/v1/packs` returning 10 packs).
  - Not yet behind Caddy HTTPS (needs a subdomain pointed to `209.209.42.142` for full mobile PWA Service Worker install over HTTPS).
  - Note: `vps-tino` (`chemglee-vps`, `93.127.143.153`) was skipped because `/` is 100% full (`517 MB` free; `106 GB` in `~/backups` + `17.3 GB` reclaimable Docker cache).

## Map
- Repo root `PRD.md` and `ARCHITECTURE.md` hold the canonical product and technical specifications.
- `content/packs/` holds the source-of-truth Topic Pack JSONs shared by backend and frontend bundler.

## Known gaps / don't trust this for
- `architecture/`, `decisions/`, `implementation/` subdirectories under `Project_Memory/DZIDZO/` are not yet split out; refer directly to `PRD.md` and `ARCHITECTURE.md` in `/home/shadowe/Projects/Rural HBEC`.
- Rule-based rubric feedback engine is active in MVP; optional LLM plug-in for queued essays is deferred to v1.1.

## Related
- Reports: `SOFTWARE-ENGINEER/reports/DZIDZO-2026-12-02-mvp-foundation-and-offline-pwa.md`
