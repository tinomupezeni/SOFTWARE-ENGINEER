# Suburb reference data: sourcing and scale decisions

## Nationwide suburbs sourced from GeoNames, not Google Maps
When widening suburb coverage from the 6-suburb Bulawayo pilot, Google Maps
Platform (Places Autocomplete/Geocoding) was explicitly rejected in favor of
a one-time offline import from the GeoNames `ZW` populated-places dump. The
reasons were project-specific, not generic: `AGENTS.md`'s offline-first /
small-data-bundle mandate rules out a per-keystroke network dependency, and
both web and mobile pickers were already built around fetch-once-cache-and-
match-locally — a live API would have meant rearchitecting the picker, not
just widening a table. Full reasoning: `docs/architecture/adr/012-
nationwide-suburbs-from-geonames.md` in the MARITCHO repo. Anyone tempted to
reach for a geocoding API for this project's location features should read
that ADR first — the rejection reasons apply to any similar "need more
location data" ask, not just this one.

## `suburbs.name` stays the primary key — not a surrogate id
Widening to ~2,100 rows surfaced 68 nationally-duplicate suburb names. The
alternative to disambiguating them (province/city/ordinal suffix cascade)
would have been a surrogate `id` primary key, which was rejected for this
pass: `suburbs.name` is the FK target from `jobs.suburb` and
`service_areas.suburb` (string columns, not ids), so a PK change would touch
every referencing table, not just `suburbs` itself — out of proportion to
what disambiguating 68 names required. If `BACK-008` (PostGIS migration)
ever happens, revisit this: a surrogate key becomes more attractive once
`suburbs` is touched for that anyway.

## `GET /suburbs` intentionally diverges from the shared pagination cap
The shared `pagination_params` dependency (`limit` capped at 200) is correct
for per-user list endpoints, but wrong for `/suburbs`: it's public, static,
rarely-changing reference data that both clients want to fetch in full, once,
and cache — not page through. Gave the suburbs router its own `limit`/`offset`
params instead (cap 3000) rather than raising the shared cap project-wide,
which would have loosened the bound for endpoints where it matters (user-
scoped lists). If another reference-data endpoint needs the same treatment,
follow this pattern (its own bounds) rather than touching `core/pagination.py`.
