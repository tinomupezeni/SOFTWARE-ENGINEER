# mywealth-vm CD pipeline

`mywealth-vm` (`10.50.23.166`) is the sole production target as of
2026-11-29 — `restk-vps` was decommissioned as a deploy target entirely,
not kept as a second one.

## The host is shared — never forget this
mywealth-vm also runs an unrelated Wazuh SIEM (dashboard on host port
443) and a Greenbone/OpenVAS vulnerability-scanner stack, plus a
"Frugal" security-lab project. Apache owns host port 80 for unrelated
sites. **Never touch port 80/443, Apache config, or any
`greenbone-*`/`single-node-wazuh.*`/`frugal-*` container when working on
this app** — they belong to other projects on the same Docker daemon.

## Why there's no reverse proxy for this app
Apache-on-80 and Wazuh-dashboard-on-443 make a normal domain+TLS setup
non-trivial on this host (would need vhost-based routing or a
non-standard port). This was raised explicitly and the user chose to
**defer domain/TLS and stay IP:port only** for now:
- Storefront: `http://10.50.23.166:8080/`
- Admin: `http://10.50.23.166:5174/`
- Backend: `http://10.50.23.166:8000/api/`

`docker-compose.production.yml` (base, no ports published) +
`deploy/compose.mywealth-vm.yml` (override, publishes each service's
port directly on the host) together produce this. If domain/TLS is ever
revisited, that override file is the place a reverse-proxy network
attachment would go instead.

## Why the app lives on `/mnt/disk2`, not `$HOME`
The VM's root disk (`/dev/xvda2`, 49GB) is small and was at 99% used
(628MB free) as of 2026-11-29. A separate 1TB disk is mounted at
`/mnt/disk2` (857GB free) — Docker's own data-root was already migrated
there in an earlier, unrelated incident
([[FRUGAL-2026-11-17-mywealth-vm-docker-dataroot-near-full-root-disk]],
a different project's dev-log entry, same host). The app's own files
live at `/mnt/disk2/apps/swap-o-sell` for the same reason — anything
touching this host should default to that disk, not assume `$HOME` has
room.

## Deploy mechanism
Same shape the old restk-vps pipeline used — a tarball of the checked-out
commit streamed over SSH (the repo is private; no git/token lives on the
target), then `deploy/deploy-mywealth.sh` runs
`docker compose -f docker-compose.production.yml -f deploy/compose.mywealth-vm.yml up -d --build`,
health-checks the backend, and records the deployed SHA in `RELEASE_SHA`.
No Caddy-reload step exists in this script — there's nothing to reload
on this host.

## Why no sudo is needed anywhere in this pipeline
mywealth-vm has no passwordless sudo configured (confirmed: `sudo -n
true` fails). This looked like it might block automation, but the `user`
account is already in the `docker` group, and every command the deploy
script runs is a `docker compose` command — none of it needs root. This
was verified before assuming it, not guessed.

## Secrets
`MYWEALTH_HOST`, `MYWEALTH_USER`, `MYWEALTH_PORT`, `MYWEALTH_SSH_KEY` —
a dedicated ed25519 keypair generated for CI specifically (not anyone's
personal SSH key), with only the public half installed in
`~/.ssh/authorized_keys` on the VM. Verified it authenticates before
trusting it in the workflow.

## Known pending items (as of 2026-11-29)
1. The `MYWEALTH_*` GitHub Actions secrets haven't been set yet — this
   session's own safety guardrail blocked `gh secret set` as a
   sensitive/destructive action; the user needs to run it (or explicitly
   re-approve).
2. Root-disk cleanup (journal vacuum, old log rotation, `apt autoremove`)
   is approved but not yet run — needs the user's sudo password.
3. `VITE_API_URL` on the live `.env.production` needs correcting — see
   [[SWAP-O-SELL-2026-11-29-mywealth-vm-vite-api-url-points-to-wrong-host]].

## Related
- Report: `reports/SWAP-O-SELL-2026-11-29-mywealth-vm-cd-pipeline.md`
  (full investigation narrative and exact pending commands)
- `deploy/README.md` in the repo itself
