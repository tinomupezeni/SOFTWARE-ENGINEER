# System Architecture — TESC / ScalarEye

## Overview

TESC is structured as a single Django 5 REST Framework backend API backed by PostgreSQL 15 and Redis/Celery, serving two independent React Single Page Applications (SPAs):

```
                         ┌─────────────────────┐
                         │   PostgreSQL 15      │
                         │  (single database,   │
                         │  institution-scoped  │
                         │  via FK, not schema)  │
                         └──────────┬───────────┘
                                    │
                         ┌──────────┴───────────┐
                         │   Django REST API      │
                         │   (backend/, DRF)      │
                         │   + Celery worker      │
                         │   + Redis (broker/cache)│
                         └──────┬────────┬────────┘
                                │        │
                 ┌──────────────┘        └──────────────┐
                 │                                       │
     ┌───────────┴───────────┐             ┌─────────────┴────────────┐
     │  inst/ (Vite + React)   │             │  frontend/ (Vite + React) │
     │  Institution admin UI   │             │  Superadmin / national UI │
     │  scoped to one          │             │  cross-institution        │
     │  institution_id          │             │  analytics + management   │
     └──────────────────────────┘             └──────────────────────────┘
```

## Backend Services (`backend/`)

- **`academic`**: `Student`, `Institution`, `Facility`, `Graduate`, fee models, and secondary domain tables (`IndustryPlacement`, `StudentScholarship`, `InternationalMobility`, `InCountryTransfer`, `StudentInclusivity`, `StudentWorkForFees`, `StudentISEOP`, `StudentEnrollment`, `Equipment`).
- **`faculties`**: `Faculty`, `Department`, `Program`, `AcademicYear`, `AcademicTerm`, `AcademicLevel`, `Module`.
- **`staff`**: `Staff`, `Designation`, `Vacancy`, `StaffDepartment`.
- **`users`**: `CustomUser` (auth), `Person` (shared identity across roles), `Role`, `Permission`, `AuditTrail`.
- **`instauth`**: Institution-admin authentication and OTP flow (`InstitutionAdmin` link table).
- **`iseop`**: Dedicated program tracking for ISEOP initiatives.
- **`innovation`**: Research hubs, projects, intellectual property, grants.
- **`reports`**: Dynamic report generation and Report Studio (`GeneratedReport`).
- **`analysis`**: Statistical and aggregate analysis endpoints (no models of its own).
- **`core`**: Base project settings, Celery tasks, crypto utilities (`Fernet`), and isolation mixins.

## Frontends

- **`inst/` (Institution Admin UI)**:
  - Vite + React + TypeScript + Tailwind CSS + shadcn/ui.
  - Used by institutional staff to manage students, staff, programs, and graduation for their specific institution.
  - Communicates via `/api/instauth/login/` and institution-scoped `/api/...` endpoints.
- **`frontend/` (Superadmin / National UI)**:
  - Vite + React + TypeScript + Tailwind CSS + shadcn/ui.
  - Used by national administrators for cross-institution analytics, dashboards, and system-wide reporting.
  - Communicates via `/api/users/token/` (SimpleJWT).
  - Note: These are separate codebases, not a shared-package monorepo.

## Environments & Infrastructure

- **Production & Staging (`tesc-prod`, `10.50.200.35`):** Blue-green deployment under Docker Compose (`docker-compose.yml` + `docker-compose.bluegreen.yml`). Shared singletons (`db` Postgres 15, `redis`, and `nginx` container `tesc-main-nginx-1`) serve two colored stateless app tiers (`backend-{blue,green}`, `celery-worker-{blue,green}`, `frontend-client-v2-{blue,green}`, `frontend-admin-v2-{blue,green}`). CloudPanel terminates TLS publicly and reverse-proxies all four domains to `http://10.50.200.35:80`:
  - Active color (currently `blue`): `tesc.zchpc.ac.zw` (`frontend/`) and `tesc-inst.zchpc.ac.zw` (`inst/`), both proxying `/api/` to `backend-<active>`.
  - Inactive color (currently `green`): `tesc-staging.zchpc.ac.zw` (`frontend/`) and `tesc-inst-staging.zchpc.ac.zw` (`inst/`), both proxying `/api/` to `backend-<inactive>`.
- **Image Deployment:** Blue-green images (`tesc-{backend,main,inst}-{blue,green}:<short-sha>`) are built directly on `tesc-prod` for the idle color via `scripts/bluegreen-deploy.sh` and promoted via atomic nginx reload in `scripts/bluegreen-cutover.sh` (replacing the older staging-VM SFTP tarball process). Legacy pre-blue-green `tinotenda762/tesc-*:fcf6985` containers remain running on ports `8000`/`8081`/`8082`.
- **Backup & Staged HA DB Node (`tesc-staging`, `10.50.1.37`):** Retired as the primary staging build host; holds nightly DB backups and hosts Patroni (`pg-staging`, port `5433`), `etcd`, and HAProxy (`127.0.0.1:5000`/`5001`) for the staged 3-node HA DB cluster alongside `erp-vm` (`10.50.14.12`, 3rd etcd arbiter) and `tesc-prod` (`10.50.200.35`, currently missing its HA containers under snap Docker — see `DevOps_and_Infrastructure/TESC-2026-12-25-prod-dual-daemon-rollback-and-ha-node-missing.md`).
