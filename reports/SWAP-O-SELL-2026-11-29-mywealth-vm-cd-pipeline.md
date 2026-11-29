# Replace restk-vps CD target with a GitHub Actions pipeline to mywealth-vm

**Date:** 2026-11-29
**Project:** SWAP-O-SELL
**Type:** Infrastructure / CI-CD setup
**Status:** Completed — pipeline is live and verified end-to-end (one
cosmetic manual step remains, see Follow-ups)

## Update: final architecture differs from the original plan below

The SSH-streaming approach described in the rest of this report (dedicated
deploy key, `MYWEALTH_SSH_KEY`/`HOST`/`USER`/`PORT` secrets) **never
actually worked** — discovered on the very first real deploy attempt
that `10.50.23.166` is a private (RFC1918) IP with no route from
GitHub-hosted runners at all, regardless of secrets or keys being
correct. Pivoted to a **self-hosted GitHub Actions runner installed
directly on mywealth-vm** (polls GitHub over outbound HTTPS only, no
inbound firewall/NAT change needed), then further **containerized** that
runner (`mywealth-vm-runner:1`, a self-built image — not pulled from a
third-party registry, given this is a shared security-sensitive host) so
it survives both crashes and VM reboots via Docker's own
`--restart unless-stopped` policy, without needing a new systemd unit or
any additional sudo access beyond what was already used for the
containerd fix below. See
`Project_Memory/SWAP-O-SELL/implementation/mywealth-vm-cd-pipeline.md`
for the current, accurate architecture — treat anything below this point
in this report as historical narrative of how we got here, not the
current state.

Two more issues were found and fixed getting the first real deploy to
succeed, both logged separately:
- `DevOps_and_Infrastructure/SWAP-O-SELL-2026-11-29-compose-env-file-path-resolved-relative-to-checkout.md`
- `DevOps_and_Infrastructure/SWAP-O-SELL-2026-11-29-containerd-dataroot-never-migrated-filled-root-disk.md`
  (the big one — root disk hit **0 bytes free** mid-build; fixed and
  verified every container on the shared host came back correctly)

And two CI-blocking bugs unrelated to deployment mechanics, also logged
separately:
- `Backend_and_API/SWAP-O-SELL-2026-11-29-bytescale-migration-files-never-committed-broke-ci.md`
- `Backend_and_API/SWAP-O-SELL-2026-11-29-stale-public-id-test-fixtures-and-missing-location-validation.md`

Verified end-to-end: pushed to `main`, watched all 4 CI jobs pass, the
`deploy` job build and run on the containerized runner, confirmed the
deployed `RELEASE_SHA` on the VM matches, backend health check returns
`200`, storefront returns `200`.

## Original summary (superseded in part, see update above)
Set up a GitHub Actions CD pipeline deploying Swap-O-Sell to
`mywealth-vm`, which the user designated as the sole production target,
replacing the existing `restk-vps` deploy target entirely rather than
adding a second one. Investigated the live host first rather than
assuming it matched `restk-vps`'s topology, since an earlier report
(`DevOps_and_Infrastructure/SWAP-O-SELL-2026-10-24-vm-topology-mismatch.md`)
had already flagged that mismatch.

## Context / Trigger
User asked to check out `mywealth-vm`, SSH in, and come up with a plan
for a CD pipeline from GitHub. mywealth-vm had been deployed to by hand
on 2026-10-24 (exact-archive transfer, no git, no automation) and never
had CI/CD wired up — the original deployment report's own follow-ups list
explicitly named this as deferred work.

## Scope
**Included:** GitHub Actions workflow changes, a new deploy script and
Compose override for mywealth-vm, removing the restk-vps deploy target,
generating and installing a dedicated CI deploy key, documentation.
**Excluded, by explicit user decision:** domain/TLS setup for
mywealth-vm (stays IP:port only, matching how it already ran) — a
separate decision point was raised and the user chose to defer this.

## Method
SSHed into the host first and inventoried it before writing anything:
disk layout, Docker state, running containers (discovering this is a
**shared host** also running an unrelated Wazuh SIEM and Greenbone/
OpenVAS vulnerability-scanner stack), port ownership (Apache on 80,
Wazuh's dashboard on 443), sudo posture (no passwordless sudo, but the
`user` account is already in the `docker` group so deploy operations
need no sudo at all), and the live `.env.production` / compose override
already running by hand. Then presented the live findings plus three
concrete decision points to the user via explicit questions, rather than
assuming defaults, before writing any code: deploy trigger scope
(resolved: mywealth-vm becomes sole prod target), disk cleanup
(approved), and domain/TLS scope (deferred, stay IP:port only).

## Decisions & Findings
- **mywealth-vm is genuinely up to date already:** its `RELEASE_SHA`
  (`aeb51ade...`) matched the repo's actual `main` HEAD exactly at
  investigation time — this was pure automation work, not a "catch up a
  stale deploy" problem.
- **Root disk is critically low:** `/dev/xvda2` (49GB) at 99% used,
  628MB free. Docker's data-root was already migrated to the larger
  `/mnt/disk2` disk in an earlier, unrelated incident
  (`DevOps_and_Infrastructure/FRUGAL-2026-11-17-mywealth-vm-docker-dataroot-near-full-root-disk.md`),
  so this doesn't block Docker builds directly, but 628MB free on the OS
  disk itself is thin regardless. User approved cleanup; see Follow-ups
  — the actual privileged commands are pending (this session's own
  permission guardrail blocks editing/running privileged remote commands
  without the user directly approving each one).
- **Found a real, separate bug while templating the production env
  file:** `VITE_API_URL` on mywealth-vm was baked to an absolute domain
  (`swaposell.hpc.ac.zw`) that resolves to a *different* server entirely
  (`102.217.49.126`, not the VM's own `10.50.23.166`) — meaning real
  browser API calls from the storefront likely fail silently in
  production right now. See
  `Frontend_and_UI/SWAP-O-SELL-2026-11-29-mywealth-vm-vite-api-url-points-to-wrong-host.md`.
  The corrected value (`VITE_API_URL=/api/`, relative/same-origin,
  matching what `nginx.conf` is actually built to proxy) is documented in
  the new `deploy/README.md` template; applying it to the live file is
  one of the three pending manual steps.
- **No passwordless sudo, but none needed:** every command the deploy
  script runs (`docker compose build/up/exec`) already works as the
  unprivileged `user` account, since it's in the `docker` group. This
  significantly de-risked the plan — no sudo-dependent step exists in
  the actual CD path.
- **Followed the existing, already-proven pattern rather than inventing
  a new one:** the restk-vps pipeline already used a tarball-over-SSH
  deploy (no git on the target, since the repo is private) with
  dedicated deploy-only secrets, not the user's personal key. Replicated
  that exact shape for mywealth-vm rather than introducing e.g. a
  git-pull-based or webhook-based mechanism.

## Changes Made
- `.github/workflows/ci.yml`: `deploy` job now targets `MYWEALTH_HOST`/
  `MYWEALTH_USER`/`MYWEALTH_PORT`/`MYWEALTH_SSH_KEY` secrets and streams
  to `/mnt/disk2/apps/swap-o-sell`, calling the new deploy script.
- `deploy/deploy-mywealth.sh` (new, replaces `deploy/deploy.sh`):
  targets the VM's actual app path, skips the Caddy-reload step entirely
  (no reverse proxy exists for this app on this host), health-checks
  directly against the published backend port.
- `deploy/compose.mywealth-vm.yml` (new): the host-port-publishing
  Compose override, now tracked in git — it previously existed only as
  an untracked, hand-made file living solely on the VM.
- `docker-compose.production.yml`: backend healthcheck's hardcoded
  restk-vps-domain `Host` header replaced with
  `${HEALTHCHECK_HOST:-localhost}`, since the base file is no longer
  written for one specific domain.
- `deploy/README.md`: rewritten for the new sole target, including a
  corrected `.env.production` template.
- Removed `deploy/deploy.sh` and `deploy/caddy/swaposell.caddy`
  (restk-vps-specific, no longer referenced anywhere).
- Generated a dedicated `ed25519` CI deploy keypair (not the user's
  personal key) and installed its public half in `~/.ssh/authorized_keys`
  on mywealth-vm for the `user` account; verified it authenticates.
- Committed: `6f0d835` in `swap-o-sell` (local only — not pushed yet,
  pending the user's go-ahead per this session's established pattern for
  this repo).

## Verification
- `docker compose ... config` (locally, against a throwaway test
  `.env.production`) confirmed the base + mywealth-vm override Compose
  files merge correctly: health check uses the VM's IP, ports 8000/8080/
  5174 all publish as expected.
- `bash -n deploy/deploy-mywealth.sh` — syntax OK.
- Verified the new deploy key actually authenticates to mywealth-vm as
  `user` (confirmed `docker` group membership, so no sudo needed) before
  trusting it for CI use.
- Did not run an actual end-to-end CD deploy in this pass — the first
  real run will happen either when the user pushes to `main` after
  completing the manual steps below, or on request.

## Follow-ups / Deferred
1. **Apply the `VITE_API_URL` fix** to the live `.env.production` on
   mywealth-vm (commands given in the linked bug-log entry) — doesn't
   block the pipeline itself, only affects whether real browser API
   calls resolve correctly; still pending as of this report.
2. Domain/TLS for mywealth-vm remains explicitly deferred (IP:port only,
   by the user's own choice this session).
3. The old `MYWEALTH_SSH_KEY`/`HOST`/`USER`/`PORT` GitHub Actions secrets
   (from the abandoned SSH approach) are still set on the repo but no
   longer used by the workflow — harmless, but could be removed.
4. The `before-inventory.txt` captured on the VM before the containerd
   migration, and the Dockerfile/entrypoint used to build the runner
   image, live at `/mnt/disk2/containerd-migration/` and
   `/mnt/disk2/runner-image/` respectively on the VM — not committed to
   the repo (they're host-local artifacts, not application code), but
   worth knowing they exist there if this needs revisiting.

## References
- `Frontend_and_UI/SWAP-O-SELL-2026-11-29-mywealth-vm-vite-api-url-points-to-wrong-host.md`
- `DevOps_and_Infrastructure/SWAP-O-SELL-2026-10-24-vm-topology-mismatch.md`
- `DevOps_and_Infrastructure/FRUGAL-2026-11-17-mywealth-vm-docker-dataroot-near-full-root-disk.md`
- `reports/SWAP-O-SELL-2026-10-24-vm-deployment.md`
- `/home/shadowe/Projects/swap-o-sell/deploy/README.md`

---

**Completed By:** tinomupezeni (with Claude Sonnet 5)
**Duration:** ~1 session
