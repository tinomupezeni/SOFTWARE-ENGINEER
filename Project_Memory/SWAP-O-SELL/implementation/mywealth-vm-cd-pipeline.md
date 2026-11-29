# mywealth-vm CD pipeline

`mywealth-vm` (`10.50.23.166`) is the sole production target as of
2026-11-29 — `restk-vps` was decommissioned as a deploy target entirely,
not kept as a second one.

## The host is shared — never forget this
mywealth-vm also runs an unrelated Wazuh SIEM (dashboard on host port
443), a Greenbone/OpenVAS vulnerability-scanner stack, and a "Frugal"
security-lab project. Apache owns host port 80 for unrelated sites.
**Never touch port 80/443, Apache config, or any
`greenbone-*`/`single-node-wazuh.*`/`frugal-*` container when working on
this app** — they belong to other projects on the same Docker daemon.
Any action that restarts Docker or containerd briefly interrupts every
one of those too — always capture a before/after inventory
(`docker ps -a`, restart policies, volumes, networks) before doing that,
same discipline [[FRUGAL-2026-11-17-mywealth-vm-docker-dataroot-near-full-root-disk]]
established.

## Why there's no reverse proxy for this app
Apache-on-80 and Wazuh-dashboard-on-443 make a normal domain+TLS setup
non-trivial on this host. This was raised explicitly and the user chose
to **defer domain/TLS and stay IP:port only** for now:
- Storefront: `http://10.50.23.166:8080/`
- Admin: `http://10.50.23.166:5174/`
- Backend: `http://10.50.23.166:8000/api/`

`docker-compose.production.yml` (base, no ports published) +
`deploy/compose.mywealth-vm.yml` (override, publishes each service's
port directly on the host) together produce this.

## GitHub-hosted runners cannot reach this host — use a self-hosted one instead
`10.50.23.166` is a private (RFC1918) address. The first real deploy
attempt on a GitHub-hosted runner failed outright — connection
unreachable, in ~5 seconds, no SSH handshake even attempted — because
there is no route from GitHub's cloud to a private IP, full stop. No
secret, key, or firewall tweak on the GitHub side fixes this.

**Solution: a self-hosted GitHub Actions runner installed directly on
the VM.** It polls GitHub over outbound HTTPS only — no inbound
firewall/NAT change needed at all. The `deploy` job then runs locally on
the VM (`runs-on: [self-hosted, mywealth-vm]`), with no SSH/tar-streaming
in the workflow at all.

### The runner is containerized, not a bare process or systemd service
The VM has no passwordless sudo, which ruled out installing the
runner's own `svc.sh install` (a systemd unit, needs root) without the
user directly running it. Instead: built a small, self-authored Docker
image (`mywealth-vm-runner:1` — not pulled from a third-party registry,
since this is a shared, security-sensitive host) containing just the
runner binary's OS dependencies plus `docker-ce-cli` +
`docker-compose-plugin`, and run it as a container with
`--restart unless-stopped`. Since `docker.service` was already confirmed
`enabled` at boot (`systemctl is-enabled docker.service`), this means
the container — and therefore the runner — survives both crashes and a
full VM reboot, without creating any new systemd unit and without
needing sudo beyond what running `docker run`/`docker build` already
requires (`user` is already in the `docker` group).

Key details of the container setup:
- **Registration persists via a bind mount, not baked into the image.**
  `/mnt/disk2/actions-runner` (the runner's binary, `_work`, and its
  `.runner`/`.credentials` registration files) is bind-mounted into the
  container at the same path. The runner was registered once, as a bare
  process, before containerizing — the container reuses that exact
  registration unchanged. Rebuilding/replacing the container image later
  never requires re-registering, since none of that state lives in the
  image.
- **Docker-outside-of-Docker (DooD), not Docker-in-Docker.** The
  container does not run its own Docker daemon — it bind-mounts the
  host's `/var/run/docker.sock` and talks to the *host's* dockerd
  through its own `docker`/`docker compose` CLI. This means
  `docker compose build`/`up` triggered from inside the runner container
  actually builds/runs containers on the host, as siblings of the
  runner container itself, not nested inside it.
- **Runs as root inside the container** (`RUNNER_ALLOW_RUNASROOT=1`)
  deliberately, to avoid GID-matching the mounted docker socket — this
  is a single trusted CI workload (this repo's own workflow only), not a
  multi-tenant/untrusted-code runner, so the usual "don't run containers
  as root" caution doesn't carry the same weight here.
- **`/mnt/disk2` is bind-mounted into the container at the identical
  host path**, not just `/mnt/disk2/actions-runner`. This matters
  because of a DooD subtlety: `docker compose`'s build-context reading
  happens client-side (inside this container, fine either way), but its
  `env_file:` reading also happens client-side and needs the *exact same
  path* to resolve inside the container as the one the daemon will be
  told about — so `SWAPOSELL_CONFIG_DIR=/mnt/disk2/apps/swap-o-sell`
  must exist at that identical path inside the runner container too, or
  `deploy-mywealth.sh` can't find `.env.production`.

### Rebuilding or replacing the runner container
```bash
cd /mnt/disk2/runner-image   # Dockerfile + entrypoint.sh live here
docker build -t mywealth-vm-runner:<new-tag> .
docker stop mywealth-vm-runner && docker rm mywealth-vm-runner
docker run -d --name mywealth-vm-runner --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /mnt/disk2/actions-runner:/actions-runner \
  -v /mnt/disk2:/mnt/disk2 \
  mywealth-vm-runner:<new-tag>
```
No `REPO_URL`/`REG_TOKEN` needed for this — `.runner`/`.credentials`
already exist on the bind-mounted `/mnt/disk2/actions-runner`, so
`entrypoint.sh` skips registration and goes straight to `./run.sh`.

## Why the app's persistent config lives on `/mnt/disk2`, not inside the checkout
`deploy-mywealth.sh` resolves its own source directory from wherever
it's invoked from (the runner's own checkout), but keeps
`.env.production` and `RELEASE_SHA` at a fixed, separate
`SWAPOSELL_CONFIG_DIR` (`/mnt/disk2/apps/swap-o-sell`) — deliberately
**outside** the checkout, because `actions/checkout` runs
`git clean -ffdx` before every run, which would delete an untracked
`.env.production` sitting inside it.

`docker-compose.production.yml`'s backend service needs its own
separate fix for this split to actually work:
`env_file: "${SWAPOSELL_ENV_FILE:-.env.production}"` — a Compose
service's `env_file:` key is resolved relative to the **project
directory** (the checkout), a completely different mechanism from the
`--env-file` CLI flag that `deploy-mywealth.sh` also passes (that one
only feeds `${VAR}` interpolation *within* the YAML). `deploy-mywealth.sh`
exports `SWAPOSELL_ENV_FILE` to the real absolute path before invoking
`docker compose` to make this resolve correctly. See
[[SWAP-O-SELL-2026-11-29-compose-env-file-path-resolved-relative-to-checkout]].

## Why the app lives on `/mnt/disk2` at all
The VM's root disk (`/dev/xvda2`, 49GB) is small and has twice now hit a
critical-space incident — once for Docker's own `data-root` (Nov 17,
[[FRUGAL-2026-11-17-mywealth-vm-docker-dataroot-near-full-root-disk]]),
and again on 2026-11-29 when this app's first real CD build tipped the
root disk to **0 bytes free**, because a separate system `containerd`
service's own storage root had never been migrated the first time — see
[[SWAP-O-SELL-2026-11-29-containerd-dataroot-never-migrated-filled-root-disk]].
Both Docker's `data-root` *and* containerd's `root` now point at
`/mnt/disk2`. Root disk sits at ~23GB free as of 2026-11-29 after that
fix plus a log/journal cleanup.

**Guardrail for next time:** on this host, "Docker's storage is
correctly placed" requires checking *both*
`docker info --format '{{.DockerRootDir}}'` **and**
`grep root /etc/containerd/config.toml` — they are two independently
configured things, not one.

## Why no sudo is needed for day-to-day deploys
Every command the deploy script runs (`docker compose build/up/exec`,
and now `docker run`/`docker build` for the runner container itself) is
a `docker` command — none of it needs root, since `user` is already in
the `docker` group. Sudo was only ever needed for the one-time
containerd migration and log cleanup, not for anything that happens on
an ongoing basis.

## Secrets
`MYWEALTH_SSH_KEY`/`HOST`/`USER`/`PORT` were created for the
original (non-working) SSH approach and are still set on the repo but
**no longer used** by the workflow — harmless to leave, could be removed.

## Known pending items (as of 2026-11-29)
- `VITE_API_URL` on the live `.env.production` still needs correcting —
  see [[SWAP-O-SELL-2026-11-29-mywealth-vm-vite-api-url-points-to-wrong-host]].
- Domain/TLS remains explicitly deferred (IP:port only, by choice).

## Related
- Report: `reports/SWAP-O-SELL-2026-11-29-mywealth-vm-cd-pipeline.md`
  (full investigation narrative, including the abandoned SSH approach —
  read the "Update" section at the top first)
- `deploy/README.md` in the repo itself
