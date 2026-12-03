# SWAP-O-SELL — Memory Index

**Last updated:** 2026-12-03
**Project repo:** /home/shadowe/Projects/swap-o-sell
**One-line what-it-is:** A swap-plus-cash marketplace (Lovable-bootstrapped storefront + separate admin SPA + Django/DRF backend) where buyers can trade a listing, cash, or both for a seller's item.

Read this file first, every session, before touching the codebase. It
should be enough to understand what the project is and why it's built the
way it is without reading source. If something here is stale or wrong,
fix it in the same session you notice — don't leave it for later.

## What this project is
Swap-O-Sell is a consumer marketplace with three deployable units: a public
storefront (`swappify-social-hub/`, React + Vite + shadcn/Tailwind, originally
bootstrapped from Lovable.dev), a separate internal admin SPA (`admin/`, React
+ Vite, static Nginx image in production), and a Django 5 / DRF backend
(`backend/`). Its defining feature beyond a normal marketplace is **swap
offers**: a buyer can propose one of their own active listings plus an
optional cash top-up in exchange for a seller's swap-enabled listing, handled
through a dedicated `SwapOffer` model rather than forcing two-sided trades into
the existing single-product `Order` model. All public-facing user/product
identifiers are UUIDs (`public_id`) layered over stable internal integer PKs.

## Current state
- **Live/deployed (changed 2026-11-29):** `mywealth-vm` is now the sole
  production target (`10.50.23.166`) — `restk-vps` was decommissioned as
  a deploy target by explicit decision, not kept as a second one. No
  domain/TLS for this app on mywealth-vm (deliberately deferred, by
  choice, not oversight): reachable by IP only —
  storefront `:8080`, admin `:5174`, backend `:8000`. mywealth-vm is a
  **shared host**: it also runs an unrelated Wazuh SIEM and Greenbone/
  OpenVAS vulnerability-scanner stack; Apache owns host port 80 and
  Wazuh's dashboard owns host port 443, both for unrelated purposes —
  never touch either for this app. App lives at
  `/mnt/disk2/apps/swap-o-sell` (not `$HOME` — see disk note below).
  See [[mywealth-vm-cd-pipeline]].
- **CD pipeline (new 2026-11-29, live and verified end-to-end):** GitHub
  Actions (`.github/workflows/ci.yml`) deploys to mywealth-vm on every
  push to `main`. The original SSH-streaming plan (dedicated deploy key,
  `MYWEALTH_*` secrets) **never actually worked** —
  `10.50.23.166` is a private IP, unreachable from GitHub-hosted
  runners, discovered on the first real deploy attempt. Pivoted to a
  **self-hosted runner installed directly on the VM**, then
  **containerized** it (`mywealth-vm-runner:1`, self-built image) so it
  survives reboots via Docker's own `--restart unless-stopped` — no new
  systemd unit, no extra sudo beyond what the containerd fix below
  already used. Full architecture, including the DooD (docker-outside-
  of-docker) setup and why `/mnt/disk2` is bind-mounted into the runner
  container: [[mywealth-vm-cd-pipeline]]. The old `MYWEALTH_SSH_KEY`/
  `HOST`/`USER`/`PORT` secrets are still on the repo but unused now —
  harmless, could be cleaned up.
  Getting the first real deploy to succeed also surfaced and fixed: a
  Compose `env_file:` path-resolution bug
  ([[SWAP-O-SELL-2026-11-29-compose-env-file-path-resolved-relative-to-checkout]]),
  and — the big one — a separate system `containerd` service whose own
  storage root was never migrated off the small disk in the Nov 17
  incident below, which tipped the root disk to **0 bytes free** mid-build
  ([[SWAP-O-SELL-2026-11-29-containerd-dataroot-never-migrated-filled-root-disk]]).
  Root disk now sits at ~23GB free. Two CI-blocking bugs unrelated to
  deployment mechanics were also found and fixed along the way: the
  entire Bytescale/MinIO migration's app files had never actually been
  committed despite three earlier commits depending on them
  ([[SWAP-O-SELL-2026-11-29-bytescale-migration-files-never-committed-broke-ci]]),
  and the stale test fixtures noted below.
- **Resolved 2026-11-29:** mywealth-vm's `VITE_API_URL` was baked to
  `https://swaposell.hpc.ac.zw/api/`, a domain resolving to a *different
  server* — fixed to `VITE_API_URL=/api/` (relative, same-origin,
  matching `nginx.conf`'s proxy), redeployed via the CD pipeline, and
  verified: `curl http://10.50.23.166:8080/api/health/` (through the
  storefront's own nginx, the same path a real browser's JS actually
  takes) now returns `200`, and the old wrong domain is confirmed absent
  from the built JS bundle. See
  [[SWAP-O-SELL-2026-11-29-mywealth-vm-vite-api-url-points-to-wrong-host]].
- **Recently completed:** PostgreSQL migration (replacing a silent SQLite
  fallback), public UUID identifiers for users/products, swap-offer MVP
  (create/accept/decline/withdraw, no settlement yet), messaging UUID
  contract fixes, admin/client user separation in the admin Users page,
  proximity-distance product listings, Google sign-in wired into the
  storefront (commits `64302bd`, `aeb51ad` — `VITE_GOOGLE_CLIENT_ID` now
  flows through as a build arg alongside `VITE_API_URL`).
  Also recently fixed: `VITE_API_URL` silently never being baked into any
  production storefront build (every prior production deploy's storefront
  was hardcoded to call the end user's own `localhost:8000` — see
  [[vite-api-url-never-baked-in]]), and the admin SPA serving a blank page
  under its `/admin/` base path because its Nginx config SPA-fallbacks JS/CSS
  asset requests to `index.html` (see [[admin-spa-blank-page]]). On
  2026-12-03, both nginx configs were hardened further: `/assets/` paths
  now 404 hard instead of ever falling back to `index.html`, and
  `index.html` is served `no-cache` — closes the related "stale cached
  index.html references a vanished build asset" shape of the same MIME-
  type bug, which had hit production. See
  [[SWAP-O-SELL-2026-12-03-spa-fallback-served-stale-index-for-asset-urls]].
  Deploying that fix hit a **second occurrence of the GitHub Actions
  billing block** ([[SWAP-O-SELL-2026-12-03-github-actions-billing-block-recurrence]],
  same signature as the 2026-10-15 one): the push's workflow run was
  `startup_failure` with zero jobs dispatched, so the self-hosted-runner
  CD pipeline never ran. Deployed manually instead, using the
  already-configured SSH access to mywealth-vm (`~/.ssh/config` host
  alias `mywealth-vm`): rsynced the clean, already-pushed local tree to a
  scratch checkout on the VM and ran `deploy/deploy-mywealth.sh` there
  with `SWAPOSELL_SKIP_FETCH=1` (the VM has no stored GitHub credentials
  for cloning the private repo directly). Confirmed via `RELEASE_SHA` and
  a live asset-404 check. If this happens again, treat
  `startup_failure` + empty `jobs` array as the billing-block signature
  first, and fall back to this manual path rather than re-debugging CI
  YAML.
  Also: a mid-session **Bytescale → self-hosted MinIO/Pillow image
  pipeline migration** (new `modules/utils` app: `image_processing.py`,
  `views.py` serving private-bucket media through `/api/media/<key>`) was
  hardened on 2026-11-29 — pre-decode validation (format/dimension/byte
  caps, decompression-bomb guard), EXIF/metadata stripping with
  alpha-aware mode handling, animated-image support for chat attachments,
  and a size-bounded adaptive compression retry loop, with 11 new unit
  tests. See [[image-processing-pipeline]].
  While verifying it, found and fixed two migration-drift bugs: a missing
  migration for `ProductImage.thumbnail_url`
  ([[SWAP-O-SELL-2026-11-29-productimage-thumbnail-url-missing-migration]])
  and five hand-authored indexes (`Product`, `Order`, `ExperimentEvent`,
  `Payout`) that were never mirrored into their models' `Meta.indexes`
  ([[SWAP-O-SELL-2026-11-29-orphaned-indexes-missing-from-model-meta]]).
  `makemigrations --check --dry-run` is now clean (zero drift). Migration
  `swapapp/0010_productimage_thumbnail_url` creates a column that never
  existed before, so production needs a plain `manage.py migrate` — no
  `--fake` required.
  API-level testing of the real upload endpoints (not just the
  `image_processing` unit) then surfaced two **critical pre-existing
  bugs**, unrelated to the image pipeline itself, that have likely been
  broken in production this whole time: `ProductCreateSerializer.images`
  was typed `CharField` so real uploaded photo files were always rejected
  with 400 "Not a valid string" (only pasted image URLs ever worked —
  see [[SWAP-O-SELL-2026-11-29-product-image-file-upload-rejected-as-invalid-string]]),
  and `MessageCreateSerializer` let `content` default to required, so an
  attachment sent without caption text was always rejected with 400 even
  though the serializer's own `validate()` already allowed it (see
  [[SWAP-O-SELL-2026-11-29-attachment-only-messages-rejected-content-required]]).
  Both are fixed. A third-party static scanner's "unresolved target ...
  in backend" warnings for `settings.AUTH_USER_MODEL`/`ContentType`/etc.
  are false positives — `manage.py check` passes clean and
  `AUTH_USER_MODEL` is correctly set; no such scanner lives in this repo.
- **In progress / deferred:** Swap-offer **settlement** (inspection, payment
  verification, pickup OTP, product locking, disputes) is explicitly not
  built — accepted offers don't mark inventory sold yet. Scheduled
  `pg_dump` backups + restore drill for production Postgres are not set up.
  DNS/TLS for `mywealth-vm` deployment was never finished (test-only).
- **Resolved 2026-11-29 (was "known broken, not yet fixed"):** the 4
  pre-existing `modules.listings` test failures predating the `public_id`
  UUID migration — 3 were stale `Product.id` references that needed to
  be `Product.public_id`, the 4th was a real, separate bug
  (`home_sections` only validated `lat`/`lng` together, missing the
  "exactly one present" case). Re-investigated (rather than left as
  accepted debt) because the new CD pipeline's `deploy` job depends on
  this suite passing. See
  [[SWAP-O-SELL-2026-11-29-stale-public-id-test-fixtures-and-missing-location-validation]].

## Map
- `architecture/` — what the system looks like now (components, data flow,
  boundaries). Derivable from code in principle, kept here so an agent
  doesn't have to re-derive it every session.
- `decisions/` — **why** it's built this way, where "why" isn't visible
  from reading the code (alternatives considered, constraints, trade-offs
  accepted). Don't duplicate code-derivable facts here.
- `implementation/` — notes on specific non-obvious mechanisms (a tricky
  hook, an integration quirk) worth remembering without re-reading the
  code each time.
- `prompts/significant-tasks.md` — prompts that produced non-obvious
  architectural output worth reusing or referencing, not a log of every
  prompt.
- `change-history/` — dated entries, one per session/change that altered
  architecture or decisions. Not a diary of every commit — only entries
  that would otherwise force a re-read of git history to understand "how
  did we get here."

## Known gaps / don't trust this for
- This memory set was initialized retroactively on 2026-11-26 from existing
  dev-log/report history, not written incrementally — verify anything
  load-bearing against the actual code before acting on it.
- The dev-log/report filename prefix for this project has been inconsistent
  historically (`SWAP-O-SELL`, `SWAPOSELL`, and one stray `Market-Link`
  entry that is actually this project's admin-routes bug). Search all three
  when looking for this project's history; use `SWAP-O-SELL` going forward.
- Payment and WhatsApp integration credentials/flows mentioned as deferred
  in deployment reports — status not re-verified in this pass.

## Related
- Bug/issue log entries for this project: see `SOFTWARE-ENGINEER`
  technical-area folders, filename prefix `SWAP-O-SELL-` (also check
  `SWAPOSELL-` and the one `Market-Link-2026-11-03-admin-routes-not-dual-mounted-404-through-proxy.md`).
- Reports: see `SOFTWARE-ENGINEER/reports/`, filename prefix `SWAP-O-SELL-`
  / `SWAPOSELL-`.
