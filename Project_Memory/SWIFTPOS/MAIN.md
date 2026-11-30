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
- **Flutter POS Client**: Fully functional high-speed till, numpad tender inputs, chromatic muscle memory categories, live 15.5% standard VAT calculation, ZIMRA QR code generation, 4-tab manager portal with sales audit logs, and EdgeSyncService.
- **Hub Backend API**: FastAPI async server containerized with Docker, verified idempotent batch ingestion (`POST /api/v1/sync/push`), heartbeat tracking (`POST /api/v1/devices/{id}/heartbeat`), central pricing pull (`GET /api/v1/sync/pull`), and CRM customer lookups. Runs on **Postgres** in production (migrated 2026-11-30; see `decisions/database-design.md`) — SQLite remains the default for local dev only.
- **Contracts**: Canonical OpenAPI 3.1 & Dart DTO models established in `contracts/`.
- **Android release signing**: a real release keystore exists (`~/keystores/swiftpos-release.jks` on the dev machine, not in the repo); `mobile_app/android/app/build.gradle.kts` signs release builds with it when `android/key.properties` is present, falling back to debug signing otherwise.
- **Production deployment (2026-11-30)**: live on the shared `hbca-vps` host (209.209.42.142) at `~/projects/swiftpos`, as `swiftpos-postgres` / `swiftpos-hub-api` / `swiftpos-website`, routed through the shared Caddy gateway at `swiftpos.restk.tech` (website + APK download) and `swiftpos-api.restk.tech` (hub API). **Public access is pending DNS** — the subdomains don't yet have A records pointing at the VPS; see `reports/SWIFTPOS-2026-11-30-first-production-deployment-hbca-vps.md` for full detail and the outstanding follow-up.

## Key Technical Decisions
1. **Minor-Unit Arithmetic**: All monetary values are strictly stored and computed in integer cents (e.g. $1.50 = 150 cents) to prevent floating-point rounding errors and reconciliation discrepancies.
2. **Offline-First Zero Till Blocking**: Cashiers never wait on network HTTP requests. SQLite WAL commits instantly; events are queued to `outbox_queue` and flushed asynchronously.
3. **Idempotent Ingestion**: Every outbox item carries a unique `idempotency_key` ensuring network retries never duplicate sales or inventory counts.
