# SwiftPOS — Project Memory

## Overview
SwiftPOS is an offline-first, dual-currency (USD & ZiG / ZWG) Point of Sale (POS) and Back-Office retail management system for Southern African retail, supermarkets, and merchant chains. It features a queue line-speed cashier till, thermal fiscal receipts with live ZIMRA FDMS verification QR codes, local SQLite persistence in WAL mode, an atomic outbox sync queue, and an asynchronous remote monitoring hub API.

## System Topology
```
POS/
├── mobile_app/                  # Flutter 3.24+ client (Android, Linux GTK, Windows)
│   ├── lib/core/database/       # Local SQLite database (WAL mode)
│   ├── lib/core/sync/           # EdgeSyncService (outbox push, heartbeat)
│   ├── lib/features/pos/        # Rapid cashier checkout till & thermal receipt modal
│   └── lib/features/manager/    # Back-Office: Products, GRN receiving, Staff, Sales logs
├── backend/                     # FastAPI Remote Monitoring & Hub API
│   ├── app/models/              # Stores, Devices, IngestionEvents, Sales, Stock movements
│   ├── app/routes/sync_routes   # Idempotent push/pull ingestion engine (ZimPhos pattern)
│   ├── app/routes/monitoring    # Executive multi-store KPIs & till health monitoring
│   └── app/routes/crm_routes    # Django CRM bridge (customer lookups, credit sales)
├── website/                     # React + Vite + Tailwind landing page (Bun -> Nginx)
├── contracts/                   # Canonical schema contracts between Flutter & Backend
└── docker-compose.yml           # Unified deployment for Hub API + Web Landing Page
```

## Current State
- **Flutter POS Client**: Responsive phone (portrait & landscape) and tablet/desktop layouts for `LoginScreen`, high-speed checkout till (`PosScreen`), and 4-tab `ManagerPortalScreen`, with numpad tender inputs, chromatic muscle memory categories, live 15.5% standard VAT calculation, ZIMRA QR code generation, sales audit logs, and EdgeSyncService. Verified across `390x844`, `844x390`, and `1280x800` viewports via `flutter test` (fixed 2026-12-03; see `Mobile_Apps/SWIFTPOS-2026-12-03-apk-login-numpad-clipped-offscreen-on-phones.md`).
- **Hub Backend API**: FastAPI async server containerized with Docker, verified idempotent batch ingestion (`POST /api/v1/sync/push`), heartbeat tracking (`POST /api/v1/devices/{id}/heartbeat`), central pricing pull (`GET /api/v1/sync/pull`), and CRM customer lookups. Runs on **Postgres** in production (migrated 2026-11-30; see `decisions/database-design.md`) — SQLite remains the default for local dev only.
- **Contracts**: Canonical OpenAPI 3.1 & Dart DTO models established in `contracts/`.
- **Android release signing**: a real release keystore exists (`~/keystores/swiftpos-release.jks` on the dev machine, not in the repo); `mobile_app/android/app/build.gradle.kts` signs release builds with it when `android/key.properties` is present, falling back to debug signing otherwise.
- **Production deployment (2026-11-30)**: live on the shared `restk-vps` host (159.198.42.231, SSH alias `restk-vps`/`server1`) at `~/projects/swiftpos`, as `swiftpos-postgres` / `swiftpos-hub-api` / `swiftpos-website`, routed through that host's shared Caddy gateway (`caddy-proxy` container, hand-edited `~/core/Caddyfile` with `# --- SwiftPOS managed block ---` markers — not the HBEC-style generated-Caddyfile convention) at `swiftpos.restk.tech` (website + APK download) and `swiftpos-api.restk.tech` (hub API). **Confirmed live and verified over HTTPS** 2026-11-30. `restk.tech` wildcards to this host by default; `hbca-vps` only serves `probitas.restk.tech` via an explicit DNS override — SwiftPOS was briefly (same session) deployed to the wrong host (`hbca-vps`) before this was caught and fully reverted there. See `reports/SWIFTPOS-2026-11-30-first-production-deployment-hbca-vps.md` for full detail.
- **ChemgleeERP direct integration (2026-12-11, PR #1 merged to `main` at `b7364be`)**: Upgraded SQLite schema to v3 (`erp_config` table, complete structured `sale_data` in `outbox_queue`, `upsertCatalogFromErp`), pointed `EdgeSyncService` directly to ChemgleeERP `/api/v1/pos/mobile/*` with `X-POS-Device-Token` auth (`sendHeartbeat`, `flushOutboxQueue`, `pullCatalogFromErp`, `syncAll`), and added an **ERP Sync** configuration dialog in `ManagerPortalScreen`. See `reports/ChemgleeERP-2026-12-11-swiftpos-mobile-integration.md`.

## Key Technical Decisions
1. **Minor-Unit Arithmetic**: All monetary values are strictly stored and computed in integer cents (e.g. $1.50 = 150 cents) to prevent floating-point rounding errors and reconciliation discrepancies.
2. **Offline-First Zero Till Blocking**: Cashiers never wait on network HTTP requests. SQLite WAL commits instantly; events are queued to `outbox_queue` and flushed asynchronously.
3. **Idempotent Ingestion**: Every outbox item carries a unique `idempotency_key` ensuring network retries never duplicate sales or inventory counts.
