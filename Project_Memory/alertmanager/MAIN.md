# alertmanager — Memory Index

**Last updated:** 2026-12-17
**Project repo:** `/home/shadowe/Projects/alertmanager` (`github.com/tinomupezeni/alertmanager`)
**One-line what-it-is:** A standalone, drop-in observability stack (Prometheus + Alertmanager + Grafana +
optional Caddy gateway) extracted from a production deployment and genericized — no application code baked
in, meant to be pointed at any app via a small framework-agnostic webhook receiver contract.

## What this project is
A single-commit, config-only repo (no application source of its own) packaging the "what happens once an
alert fires" half of observability: Prometheus decides what counts as an alert (via `prometheus/alerts.yml`),
Alertmanager groups/dedupes/routes it to a receiver (`alertmanager/alertmanager.yml`), Grafana provides
dashboards, and an optional Caddy gateway adds TLS + basic auth in front of Prometheus/Alertmanager (neither
has auth of its own). A reference Django/DRF webhook receiver is included under `examples/`, authenticated
via a token embedded in the URL path rather than the `Authorization` header Alertmanager also sends (the
header is the documented alternative auth mechanism for receivers that prefer it).

## Current state
- **2026-12-17 — First review of this repo.** Read the whole thing (16 files, single initial commit) at the
  user's request ("check codebase called alertmanager"). Found and fixed one real, high-impact bug: every
  documented quickstart path (`README.md`, `docker-compose.yml`'s inline comment, `secrets/README.md`) told
  users to write `Bearer <token>` into the `secrets/webhook_token` file Alertmanager reads via
  `credentials_file` — but Alertmanager's `http_config.authorization` already prepends the scheme (`Bearer `
  by default) itself, so following the docs exactly produces a doubled `Authorization: Bearer Bearer <token>`
  header that breaks auth against any receiver that validates it strictly. Verified both the broken and fixed
  behavior empirically against a real `alertmanager:v0.34.0` container and a throwaway Python HTTP receiver
  (not just inferred from documentation/memory of the source). Fixed in all three locations; commit `ada402f`
  on `main`. Full detail:
  `DevOps_and_Infrastructure/ALERTMANAGER-2026-12-17-doubled-bearer-prefix-webhook-auth.md`.
  No other correctness issues found elsewhere in the repo (prometheus.yml, alerts.yml, Caddyfile, the
  Django/DRF example's models/views all checked out).

## Architecture notes (code-derivable, kept brief — see the actual files for detail)
- `docker-compose.yml`: prometheus, alertmanager, grafana, and an optional `gateway` (Caddy) service gated
  behind the `gateway` compose profile. Note: compose still interpolates every service's env at parse time
  regardless of profile, so the gateway's basic-auth env vars need real defaults even when that service never
  runs (the file already handles this — see its own comments).
- Alertmanager config does **not** do `${VAR}` substitution (unlike Prometheus) — hence the
  `url_file`/`credentials_file` + `secrets/` directory pattern instead of inlining values with env vars.
- The reference Django/DRF receiver authenticates via a token in the URL path
  (`/webhooks/alerts/<token>/`, `AlertWebhook.token`), not via the `Authorization` header Alertmanager also
  sends — that header is a documented alternative for receivers that prefer header-based auth, not something
  the shipped example itself validates.

## Known gaps / don't trust this for
This memory file was created in the same session as its first review — it has not been cross-checked across
multiple sessions. Nothing else beyond the one bug above has been verified, but a full read of every file in
the repo was done (it's small).

## Related
- Bug log: `DevOps_and_Infrastructure/ALERTMANAGER-2026-12-17-doubled-bearer-prefix-webhook-auth.md`
- Project's own `docs/INTEGRATION_GUIDE.md` and `docs/TESTING.md` are the authoritative integration/testing
  references — read those directly for anything beyond what's indexed here.
