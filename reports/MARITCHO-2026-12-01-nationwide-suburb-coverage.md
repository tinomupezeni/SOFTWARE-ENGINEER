# Nationwide Suburb Coverage for MARITCHO (Backend + Web + Mobile)

**Date:** 2026-12-01
**Project:** MARITCHO
**Type:** Architecture Decision + Feature
**Status:** Completed

## Summary
Widened MARITCHO's suburb reference data from a 6-suburb Bulawayo pilot set
to nationwide coverage (~2,100 suburbs/towns across Zimbabwe), sourced
offline from GeoNames rather than a live geocoding API, and wired the change
through backend, web, and Flutter mobile. Full decision recorded as
`docs/architecture/adr/012-nationwide-suburbs-from-geonames.md`.

## Context / Trigger
User asked: "where are u based, currently its only bulawayo suburbs" and
proposed Google Maps or another library to get all Zimbabwean suburbs. This
followed from reviewing `Project_Memory/MARITCHO/MAIN.md`, which flagged the
suburb picker as Bulawayo-only.

## Scope
**Included:** backend `suburbs` reference table expansion + new
`city`/`province` columns, `/suburbs` endpoint filters/limit, web
(`core/api/schemas.ts`, `core/api/endpoints.ts`, two display-fallback fixes),
Flutter mobile (`Suburb` model, `SuburbsRepository`), tests on all three,
the governing ADR, backlog entry, and a first-pass `FEATURES.md` parity
ledger (didn't exist before this session).

**Excluded:** a surrogate primary key for `suburbs` (still `name`) — explained
in the ADR as a deliberate scope boundary to avoid a much larger, riskier
migration touching every FK reference to `suburbs.name`. Also excluded:
`BACK-008`'s PostGIS migration, still deferred (row count grew but query
performance hasn't been measured as a problem yet); and a full feature-by-
feature web/mobile parity audit beyond the suburb picker itself (the seeded
`FEATURES.md` flags this as a first pass, not a verified audit).

## Method
1. Investigated the existing `suburbs` app (migration `e17014832001`,
   clean-architecture domain/infrastructure/interface_adapters layers) and
   `ADR-004`/`BACK-008` to understand that nationwide widening was already
   anticipated, not a new direction.
2. Rejected Google Maps/Places live geocoding against this project's
   explicit offline-first / small-data-bundle mandate (`AGENTS.md`) and the
   existing fetch-once-cache-and-match-locally picker design on both
   clients.
3. Downloaded the GeoNames `ZW.zip` populated-places dump (CC-BY 4.0),
   filtered to feature class `P`, derived `city` via nearest-anchor
   haversine to the 10 provincial-capital/national-capital places in the
   same dataset, and `province` from GeoNames' admin1 division.
4. Resolved all 68 nationally-duplicate suburb names (keeping `name` as the
   PK) via a disambiguation cascade: append province, then city, then an
   ordinal suffix, only as needed.
5. Verified the existing 6 pilot suburbs (Nkulumane, Njube, Entumbane,
   Luveve, Hillside, Kumalo) matched 1:1 against the new dataset and
   excluded them from the insert set, instead backfilling only their new
   `city`/`province` columns — so their original hand-picked centroid
   coordinates, and therefore existing distance-band matching behavior,
   are untouched.
6. Wrote and round-trip-tested (`upgrade`/`downgrade`/`upgrade`) an Alembic
   migration against a real local Postgres instance before trusting it.
7. Updated backend domain/infra/schema layers, web, and mobile consumers;
   ran each platform's test suite and static analysis.

## Decisions & Findings
- GeoNames data quality is uneven outside major cities: 68/2,101 names
  collide nationally (mostly generic rural names), and `province` (raw
  admin1) occasionally disagrees with `city` (nearest-anchor-derived) near
  provincial boundaries. Accepted as fine for a worker-matching picker
  (display/reference data), documented as a caveat in ADR-012 rather than
  silently ignored.
- Kept `suburbs.name` as the primary key rather than introducing a
  surrogate id — full rationale and trade-off in ADR-012 decision point 3.
- The shared `pagination_params` cap (`le=200`) didn't fit this endpoint
  once the table went from 6 to ~2,100 rows; gave `/suburbs` its own
  higher-capped query params (`limit` up to 3000) instead, preserving the
  "fetch the whole reference set once" pattern both clients already use.
- Found and fixed a stale `"Bulawayo"` fallback label in two web screens
  (logged separately: `Frontend_and_UI/MARITCHO-2026-12-01-stale-bulawayo-
  fallback-labels.md`) — a latent bug this change made visible, not
  introduced by it.

## Changes Made
- `backend/migrations/versions/f28b6c913d57_expand_suburbs_to_nationwide_coverage_.py`
  — new migration: adds `city`/`province` columns + indexes, backfills the
  6 pilot rows, bulk-inserts ~2,094 new suburbs.
- `backend/app/apps/suburbs/{domain,infrastructure,interface_adapters}/*`
  — `city`/`province` on the entity/model/schema; repository `search`/`city`
  filters; router gets its own `limit`/`offset` bounds (cap 3000) instead of
  the shared `pagination_params`.
- `backend/tests/test_suburbs.py` — updated for the new scale (city-scoped
  assertions instead of relying on alphabetical-default-page containing the
  pilot suburbs) and new filters; added a default-limit-returns-whole-set test.
- `backend/pyproject.toml` — per-file Ruff `E501` ignore for the generated
  seed-data migration file.
- `frontend/src/core/api/schemas.ts`, `frontend/src/core/api/endpoints.ts`
  — `city`/`province` fields; `fetchSuburbs()` requests the full set
  (`limit=3000`).
- `frontend/src/features/employer/{WorkersScreen,WorkerPublicProfileScreen}.tsx`
  — fixed stale `"Bulawayo"` fallback → `"Zimbabwe"`.
- `mobile/lib/features/suburbs/data/{models/suburb.dart,repositories/suburbs_repository.dart}`
  — `city`/`province` fields; repository requests `limit: 3000`.
- `docs/architecture/adr/012-nationwide-suburbs-from-geonames.md` (new ADR).
- `docs/backlog.md` — new `CORE-009` entry (`DONE`), `BACK-008` updated with
  a note that coverage grew but PostGIS is still deferred pending a measured
  need.
- `FEATURES.md` (new, repo root) — first-pass web/mobile parity ledger,
  didn't exist before this session; required by the paired-web/mobile
  project rule.

## Verification
- Backend: migration applied cleanly against a real local Postgres
  (`docker compose up db`), confirmed 2,100 total rows and that the 6 pilot
  suburbs retained their original coordinates; `alembic downgrade -1` then
  `upgrade head` round-tripped cleanly. Full relevant test slice
  (`-k "suburb or job or worker"`) — 118 passed. `ruff check`, `ruff
  format --check`, `mypy` — all clean.
- Web: `tsc --noEmit` clean; `vitest run` — 249/251 passed (2 pre-existing
  failures in `SignUpScreen.test.tsx`, confirmed unrelated by reproducing
  them against `git stash` of this session's changes); `eslint` clean on
  touched files.
- Mobile: `flutter analyze` — no issues; `dart format` — no changes needed;
  `flutter test` — all 57 tests passed.

## Follow-ups / Deferred
- `BACK-008` (PostGIS distance-band matching): still deferred; re-evaluate
  once query performance at ~2,100 suburbs is actually measured, not before.
- `FEATURES.md` rows beyond "Suburb / location selection" are a first-pass
  seed from folder structure, not a verified audit — a future session
  touching any of those features should confirm and tighten its row.
- Mobile has no "use my current location" GPS affordance for the suburb
  picker (web does, via `LocationSheet`); not addressed here since it's a
  net-new mobile feature, not suburb-data parity, and was out of scope for
  this task — flagged in `FEATURES.md`.

## References
- `docs/architecture/adr/012-nationwide-suburbs-from-geonames.md`
- `docs/architecture/adr/004-compound-geo-grounding.md`
- `Frontend_and_UI/MARITCHO-2026-12-01-stale-bulawayo-fallback-labels.md`
- `Project_Memory/MARITCHO/MAIN.md` (updated same session)

---

**Completed By:** tinomupezeni (with Claude)
**Duration:** Single session, 2026-12-01.
