# mywealth-vm's root disk filled to 0 bytes free: containerd's own data-root was never migrated

**Date:** 2026-11-29
**Project:** SWAP-O-SELL (found while setting up its CD pipeline; the
underlying host issue is shared/cross-project, same as the Nov 17
Docker-data-root incident)
**Environment:** Production/shared (`mywealth-vm` also runs an unrelated
Wazuh SIEM, Greenbone/OpenVAS vulnerability-scanner stack, and a
"Frugal" security-lab project)
**Severity:** Critical
**Status:** Resolved

## Summary
On 2026-11-17 (`DevOps_and_Infrastructure/FRUGAL-2026-11-17-mywealth-vm-docker-dataroot-near-full-root-disk.md`),
Docker's `data-root` was migrated from the small 49GB root disk to a
separate attached 1TB disk (`/mnt/disk2`). That migration was correct
but incomplete: this Docker install (29.x) delegates to a **separate,
independently-configured system `containerd` service** — its own
systemd unit, its own `/etc/containerd/config.toml`, with its own
`root` setting defaulting to `/var/lib/containerd` — which was never
touched by that migration. BuildKit's layer snapshots for container
builds are staged through this system containerd, not through Docker's
own (correctly-migrated) storage. Building the mywealth-vm CD pipeline
and running its first real image build consumed exactly enough of that
growing, never-migrated `containerd` storage to tip the root disk from
"low" (628MB free, already known since this session's VM inventory) to
**0 bytes free**, mid-build, with an `apt-get install` failing inside
the container with `E: You don't have enough free space`.

## Symptoms
- `docker compose build` failed with `apt-get install` reporting
  "not enough free space" inside the container, despite `docker system df`
  and `docker info --format '{{.DockerRootDir}}'` both correctly showing
  Docker's own storage on the 1TB disk with plenty of room.
- `df -h /` showed `/dev/xvda2 49G 49G 0 100% /` at the time of failure.

## Environment Details
- **Server/Host:** `mywealth-vm`
- **Services Affected:** every container on the host, briefly, during
  the fix (containerd restart interrupts all containers regardless of
  which project they belong to) — Wazuh, Greenbone/OpenVAS, Frugal,
  and swap-o-sell all needed verification afterward.
- **Related Components:** `/etc/containerd/config.toml`,
  `containerd.service`, `docker.service`, `/var/lib/containerd`

## Investigation Steps

### 1. Initial Diagnosis
`docker system df` and `docker info` both looked correct (Docker's
storage on `/mnt/disk2`), which made the failure initially confusing —
the obvious culprit (Docker's data-root) was already ruled out.

### 2. Root Cause Analysis
```bash
cat /etc/containerd/config.toml | grep -i root   # "#root = \"/var/lib/containerd\"" -- commented out, i.e. still the default
systemctl is-active containerd                    # active -- a separate service
systemctl cat docker.service | grep containerd    # ExecStart=/usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock
du -sh /var/lib/containerd                        # permission denied as non-root, but non-empty -- confirmed the real storage location
```
This Docker version doesn't bundle its own embedded containerd under
`data-root` — it connects to the host's independent system `containerd`
service via socket. `data-root` in `/etc/docker/daemon.json` has no
effect on where containerd itself stores anything.

### 3. Key Findings
- Restarting `docker.service`/`containerd.service` to apply the fix
  killed every container on the host, including 9 containers across
  Greenbone and one Frugal container that had restart policy `no`
  (long-running, "Up 12 days", but not configured to auto-restart) —
  identical pattern to `frugal-victim` needing a manual restart in the
  Nov 17 incident. Captured a full before-inventory (containers,
  restart policies, volumes, networks, images) before touching anything,
  same discipline as that incident, and used it to verify every single
  container came back in the same state afterward — caught one missed
  container (`notus-data`) this way that would otherwise have silently
  stayed down.
- `mv`-ing the old `/var/lib/containerd` to a `.bak` name **does not
  reclaim any space** when the destination is on the same filesystem —
  an initial suggestion to do this as a "safety-net rename before
  deleting" was wrong and had to be corrected to a direct `rm -rf`,
  since the data was already safely duplicated on `/mnt/disk2/containerd`
  by the `rsync` step before it.

## Root Cause
The Nov 17 migration correctly moved Docker's own `data-root`, but
didn't account for this Docker version's separate system-level
`containerd` dependency, which has an entirely independent
configuration file and storage root that `data-root` doesn't influence
at all.

## Prevention / Rule
**Guardrail:** on this Docker version (and generally, check first on any
host), verify **both** `docker info --format '{{.DockerRootDir}}'` *and*
`grep root /etc/containerd/config.toml` (or wherever `ExecStart`'s
`--containerd=` flag points) before assuming "Docker's storage" is
fully accounted for. A single `data-root` setting is not guaranteed to
cover everything a modern Docker install actually writes to disk.

## Solution

### Immediate Fix
1. Captured a before-inventory (containers/restart-policies/volumes/
   networks/images) before touching anything.
2. `sudo systemctl stop docker.service docker.socket containerd.service`
3. `sudo rsync -aHAX /var/lib/containerd/ /mnt/disk2/containerd/`
4. Set `root = "/mnt/disk2/containerd"` in `/etc/containerd/config.toml`.
5. Restarted both services; verified every container against the
   before-inventory; manually restarted the 9 containers with restart
   policy `no` that had been running (8 Greenbone + `frugal-victim`),
   including one (`notus-data`) missed on the first pass and caught by
   the inventory diff.
6. `sudo rm -rf /var/lib/containerd` (the old location, now redundant —
   confirmed safe since the content was already duplicated at
   `/mnt/disk2/containerd` by the rsync step).
7. Additional headroom: `journalctl --vacuum-size=300M` (freed 3.1GB),
   old rotated syslog/auth.log/btmp removal, `apt-get clean`/`autoremove`.
   Root disk went from **0 bytes free (100% used) to 23GB free
   (51% used)**.

### Long-term Fix
Covered by the guardrail above; this host's monitoring (it runs Wazuh!)
would be a natural place to add a root-disk-usage alert threshold, but
that's Wazuh configuration, out of scope for this investigation.

## Prevention
- [x] Configuration changes needed (`/etc/containerd/config.toml`)
- [ ] Monitoring/alerts to add — this host already runs Wazuh; a
      disk-usage alert rule would have caught this before it became
      critical. Not configured as part of this fix.
- [x] Documentation to update (`Project_Memory/SWAP-O-SELL/implementation/mywealth-vm-cd-pipeline.md`)

## Related Issues
- `DevOps_and_Infrastructure/FRUGAL-2026-11-17-mywealth-vm-docker-dataroot-near-full-root-disk.md`
  (the incomplete earlier migration this one completes)
- `reports/SWAP-O-SELL-2026-11-29-mywealth-vm-cd-pipeline.md`

## References
- `/etc/containerd/config.toml`
- `/mnt/disk2/containerd-migration/before-inventory.txt` (on the VM)

---

**Resolved By:** tinomupezeni (ran all privileged steps directly, same
as the Nov 17 incident — no passwordless sudo on this host), with
Claude Sonnet 5
**Time to Resolution:** ~40 minutes
