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
  - 3 canonical starter Topic Packs extracted from the source PDFs into `content/packs/`:
    - `eng-f3-ch02-organic-farming.json` (4.6 KB gzipped)
    - `sn-4007-n2018-p1-rondedzero-nzwisiso.json` (3.9 KB gzipped)
    - `teacher-pd-rural-agency-tpack.json` (2.9 KB gzipped)
  - Lean FastAPI backend (`backend/`) with SQLite dev / Postgres prod support, structured JSON logging, `/health/live`, `/health/ready`, gzipped pack API, idempotent `/api/v1/sync`, and ZIMSEC English/Shona rubric feedback engine. `pytest` passes (3/3).
  - Offline-first React + Vite + TypeScript + Dexie + `vite-plugin-pwa` frontend (`frontend/`) with Teacher Mode (Chalkboard Script, No-Phone Homework Bridge, Oral/Registers, ZIMSEC Quick-Marker, Offline Notes), Student Mode (Reader, Offline Auto-Marked Drills, Composition Planner + Queue-for-Feedback), Shared-Phone Profiles, and Sync Inbox. Production PWA build passes (`104.4 KB` total gzipped shell + 3 bundled packs; `sw.js` generated).
- **Dockerized & running locally:** `docker-compose.yml` runs `dzidzo-postgres` (PG 16), `dzidzo-backend` (`127.0.0.1:8086`), and `dzidzo-web` (Nginx PWA + API proxy on `http://localhost:8085`), all 3 healthy and verified end-to-end.
- **Not yet deployed:** Local Docker stack verified; no production VPS provisioned yet.

## Map
- Repo root `PRD.md` and `ARCHITECTURE.md` hold the canonical product and technical specifications.
- `content/packs/` holds the source-of-truth Topic Pack JSONs shared by backend and frontend bundler.

## Known gaps / don't trust this for
- `architecture/`, `decisions/`, `implementation/` subdirectories under `Project_Memory/DZIDZO/` are not yet split out; refer directly to `PRD.md` and `ARCHITECTURE.md` in `/home/shadowe/Projects/Rural HBEC`.
- Rule-based rubric feedback engine is active in MVP; optional LLM plug-in for queued essays is deferred to v1.1.

## Related
- Reports: `SOFTWARE-ENGINEER/reports/DZIDZO-2026-12-02-mvp-foundation-and-offline-pwa.md`
