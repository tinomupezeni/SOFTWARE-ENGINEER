# Dzidzo MVP v0.1 — Standalone Offline-First Rural Education PWA & Sync Backend

**Date:** 2026-12-02
**Project:** DZIDZO
**Type:** Architecture Decision / MVP Build
**Status:** Completed

## Summary
Designed and built the standalone MVP v0.1 of **Dzidzo**, an offline-first, low-bandwidth ZIMSEC Language & Literature PWA and lean FastAPI sync backend tailored for rural Zimbabwean schools (Renzva Primary & Ruwangwe Secondary in Nyanga; Chegutu District secondary schools). Converted two 17–19 MB scanned ZIMSEC PDFs into ~3–5 KB gzipped offline Topic Packs and verified both backend tests and the production PWA build (`~104 KB` total gzipped transfer).

## Context / Trigger
The user shared Peter Tembo's MELDT dissertation proposal (*Digital marginalisation and Teacher agency: A critical inquiry into language and literature pedagogy in resource-limited secondary schools in Chegutu district*) alongside two scanned ZIMSEC PDFs (`A-Practical-Approach-to-English-Book-3.pdf` and `Shona Emerald key 4007.pdf`), requesting a standalone MVP for both teachers and students in rural Nyanga schools with no PCs/tablets and only low-bandwidth smartphones.

## Scope
- **Included:** `PRD.md`, `ARCHITECTURE.md`, `README.md`, 3 canonical Topic Packs (`content/packs/`), lean FastAPI backend (`backend/`), offline-first React/Vite/Dexie PWA (`frontend/`), backend pytest suite, and production PWA build verification.
- **Excluded (deferred to v1.1+):** Real-time LLM streaming, multi-service architecture, native Android APK/Capacitor P2P sharing, automated bulk OCR pipeline for all 21 chapters/6 past papers, and production VPS deployment.

## Method
1. Extracted and analysed the full MELDT research proposal and compared its constraints against existing `HBEC` (`PRD.md`, `vision.md`, `Project_Memory/HBEC/MAIN.md`).
2. Inspected both scanned PDFs visually via `pdftoppm` rendering to extract accurate Form 3 English Ch. 2 (*Organic Farming*) and Shona 4007/1 N2018 (*Musumo* Chikwata A–E rubric, *Rondedzero*, *Nzwisiso*) content without OCR corruption.
3. Built a local-first Dexie/IndexedDB PWA + single FastAPI service with idempotent batch `/api/v1/sync` and structured JSON logging + `/health/live` & `/health/ready`.

## Decisions & Findings
- **Standalone lean architecture over HBEC fork:** HBEC's 10+ service VPS stack and live LLM streaming assume stable internet and 1:1 student devices. Rural Nyanga requires a single lean service + local-first IndexedDB client with Queue-and-Sync.
- **Offline-First PWA before native APK:** Delivers a `104.4 KB` gzipped initial installable app shell with zero Play Store friction on budget Android Chrome; can be wrapped via Capacitor/TWA later if SHAREit APK distribution is needed.
- **One-Phone Teacher Agency + No-Phone Homework Bridge:** Teacher Mode provides high-contrast chalkboard scripts, Web Speech read-aloud, ZIMSEC rubric quick-marking (including Shona *Chikwata A–E*), and a dedicated *No-Phone Homework* tab so learners without smartphones are never excluded.
- **Massive bandwidth reduction:** Converting scanned PDFs (17.1 MB English, 19.1 MB Shona) into structured JSON Topic Packs reduced transfer size to **4.6 KB** and **3.9 KB** gzipped (>1,000x reduction).

## Changes Made
- Created `/home/shadowe/Projects/Rural HBEC/PRD.md`, `ARCHITECTURE.md`, `README.md`, `.gitignore`.
- Created starter Topic Packs in `/home/shadowe/Projects/Rural HBEC/content/packs/`:
  - `eng-f3-ch02-organic-farming.json`
  - `sn-4007-n2018-p1-rondedzero-nzwisiso.json`
  - `teacher-pd-rural-agency-tpack.json`
- Created FastAPI backend in `/home/shadowe/Projects/Rural HBEC/backend/` (`app/main.py`, `app/routers/{health,packs,sync}.py`, `app/feedback_engine.py`, `tests/test_api.py`).
- Created Offline-First PWA in `/home/shadowe/Projects/Rural HBEC/frontend/` (`src/db.ts`, `src/sync.ts`, `src/App.tsx`, `src/components/{TeacherView,StudentView,SyncInbox}.tsx`, `vite.config.ts`).

## Verification
- Backend `pytest`: `3 passed` (`test_health_endpoints`, `test_packs_list_and_fetch`, `test_idempotent_sync_and_feedback`).
- Frontend `npm run build` (`tsc -b && vite build`): succeeded cleanly; generated `dist/sw.js` and `dist/manifest.webmanifest` (`precache 7 entries`, `100.26 KB` JS + `3.62 KB` CSS + `0.52 KB` HTML gzipped).
- Pack sizes verified via `gzip -c`: 4.6 KB (English Ch. 2), 3.9 KB (Shona 4007 N2018), 2.9 KB (Teacher Micro-PD).

## Follow-ups / Deferred
- Add Primary-level starter pack (e.g. Grade 6–7 English for Renzva Primary, Nyanga).
- Build a batch PDF-to-Pack ingestion CLI to convert the remaining chapters of *A Practical Approach to English Book 3* and *Shona Emerald Key 4007*.
- Add Playwright offline/2G E2E test and optional Docker Compose deployment for pilot hosting.

## References
- `Project_Memory/DZIDZO/MAIN.md`
- `/home/shadowe/Projects/Rural HBEC/PRD.md`
- `/home/shadowe/Projects/Rural HBEC/ARCHITECTURE.md`

---

**Completed By:** Antigravity
**Duration:** ~25 minutes
