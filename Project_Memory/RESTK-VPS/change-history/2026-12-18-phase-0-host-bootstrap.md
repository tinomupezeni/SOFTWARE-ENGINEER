# 2026-12-18 — Phase 0: host bootstrap on rest-vps

## What happened
New VPS `rest-vps` (93.127.131.93) was provisioned with SSH access as
`administrator`, but the server only accepts publickey auth and no key was
present — bootstrapped by creating a `partner` user (already existed with
a key already authorized) and adding an SSH config alias
(`~/.ssh/config`: `Host rest-vps`, `User partner`). `partner` was in the
`sudo` group but required a password; the user supplied one, used once to
write `/etc/sudoers.d/partner` (`NOPASSWD:ALL`) so future sessions don't
need the password again.

Then: installed Docker via get.docker.com, created the `proxy-tier` docker
network, and replicated the `core` compose stack (caddy-proxy, crowdsec,
shared-postgres, shared-redis) from `restk-vps`'s
`/home/winstontino/core/` — copied `docker-compose.yml` and `.env`
verbatim; the Caddyfile was rewritten to keep only the global options and
the `security`/`cors_handle` snippets (no site blocks yet, since no app
stack has migrated). Crowdsec's `config/hub` (root-owned on the source box,
couldn't be tar'd anyway) was deliberately *not* copied — it bootstraps
itself from the `COLLECTIONS` env var already in the compose file.

## Why
This is Phase 0 of a full migration of every stack on `restk-vps` to
`rest-vps`, per the user's decision to do a full cutover, staged one
compose project at a time, rebuilding app code from GitHub repos but
migrating real databases. See [[RESTK-VPS/MAIN]] for current state and
plan.

## Result
`docker ps` on `rest-vps` after bringing the stack up: `caddy-proxy`,
`shared-postgres`, `shared-redis`, `crowdsec` all `Up`, no errors in
`docker logs` for any of them.

## Follow-ups
- Decide migration order for the remaining 11+ compose projects.
- Finish reading the full 290-line Caddyfile on restk-vps (only partially
  read) before writing rest-vps's site blocks.
- Confirm whether `coolify` manages any of the live domains outside the
  static Caddyfile.
