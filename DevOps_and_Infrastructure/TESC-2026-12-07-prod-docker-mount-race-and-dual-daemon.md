# TESC Production Down After Reboot: Snap Docker Mount Race & Dual Docker Daemons

**Date:** 2026-12-07
**Project:** TESC
**Environment:** Production (`tesc-prod`, `10.50.200.35`)
**Severity:** Critical
**Status:** Investigating (root cause identified; awaiting sudo execution on `tesc-prod` to restart `snap.docker.dockerd.service` and apply permanent fix)

## Summary
All TESC production containers vanished from `docker ps -a` and `docker volume ls` following a VM reboot on 2026-12-07 after an `/dev/xvdb1` I/O error remounted the data disk read-only the previous evening. Root cause is a systemd boot race: `snap.docker.dockerd.service` started 14 seconds *before* `fsck` finished recovering `/dev/xvdb1` (`/data`) and bind-mounting `/data/snap/docker/var-lib-docker` onto `/var/snap/docker/common/var-lib-docker`, causing `dockerd` to initialize against an empty underlying directory on `/dev/xvda2`. Additionally, both `docker.service` (apt 29.5.2) and `snap.docker.dockerd.service` (snap 29.8.0) are enabled and running simultaneously on `/run/docker.sock`.

## Symptoms
- TESC production completely down: ports `80`, `443`, `8000`, `8081`, `8082` not listening.
- `docker ps -a` and `docker volume ls` both return empty (`0` containers, `0` local volumes), even though `docker images` shows 99 TESC images and `/dev/xvdb1` (`/data`) holds 174 GB of data.
- Nightly DB backups on 2026-12-07 02:00 failed with `exec /usr/bin/sh: input/output error` (20-byte `.sql.gz`) and `exec /usr/bin/pg_dump: input/output error` (0-byte `.sql`).

## Environment Details
- **Server/Host:** `tesc-prod` (`user-HVM-domU`, `10.50.200.35`)
- **Services Affected:** All TESC Docker services (`db`, `redis`, `nginx`, `backend-blue`/`green`, `celery-worker-blue`/`green`, `frontend-client-v2-*`, `frontend-admin-v2-*`)
- **Related Components:** `/dev/xvdb1` (`/data`), bind mount `/var/snap/docker/common/var-lib-docker`, `snap.docker.dockerd.service`, `docker.service`
- **Time First Observed:** Disk I/O error 2026-12-06 19:04:09 CAT; VM rebooted 2026-12-07 11:58 CAT; investigated 2026-12-07 13:10 CAT.

## Investigation Steps

### 1. Initial Diagnosis
SSH'd into `tesc-prod`, checked `docker ps -a`, `docker volume ls`, `ss -tulpn`, `uptime`, and `df -h`. Found the VM had rebooted ~1h12m earlier (`11:58 CAT`), zero containers and zero volumes reported by Docker, and no TESC ports listening.

### 2. Root Cause Analysis
Checked `docker info`, `systemctl status docker.service snap.docker.dockerd.service`, `/etc/fstab`, backup logs, and `journalctl` for both previous boot (`-b -1`) and current boot (`-b 0`).

```bash
docker info | grep -E "Docker Root Dir|Storage Driver|Containers|Images|Server Version"
systemctl status docker.service snap.docker.dockerd.service --no-pager
cat /etc/fstab
journalctl -b -1 -p err -n 30 --no-pager
journalctl -b 0 --no-pager | grep -iE "xvdb|ext4|fsck|var-lib-docker|snap\.docker"
```

### 3. Key Findings
- **Previous boot (`-b -1`):** On `2026-12-06 19:04:09`, `/dev/xvdb` suffered a write I/O error (`JBD2: I/O error when updating journal superblock for xvdb1-8`), causing `EXT4-fs (xvdb1): Remounting filesystem read-only`. That broke container log writes, Redis RDB saves, and the `02:00` `pg_dump` backups with `input/output error`.
- **Current boot (`-b 0`) timeline:**
  - `11:58:25`: `systemd-fsck[488]` started journal recovery on `/dev/xvdb1` (`data`).
  - `11:58:28`: `snap.docker.dockerd.service` started **before** `/data` and `/var/snap/docker/common/var-lib-docker` were mounted (because `/etc/fstab` marks both mounts `nofail` and the snap unit has no `RequiresMountsFor=` dependency). It loaded 0 containers and 0 volumes from the unmounted directory on `/dev/xvda2`.
  - `11:58:41`: `fsck` finished cleanly (`data: clean`).
  - `11:58:42`: `/dev/xvdb1` mounted on `/data` and bind-mounted onto `/var/snap/docker/common/var-lib-docker` with warning: `Directory /var/snap/docker/common/var-lib-docker to mount over is not empty, mounting anyway.`
  - `11:58:47`: apt `docker.service` (v29.5.2) also started via `docker.socket` alongside `snap.docker.dockerd.service` (v29.8.0), creating two competing `dockerd` daemons.
- Zero I/O errors in the current boot; `/dev/xvdb1` is clean and mounted `rw`. All real containers and Postgres data volumes remain intact on `/data/snap/docker/var-lib-docker`.

## Root Cause
1. **Boot mount race:** `/etc/fstab` defines `/data` and `/var/snap/docker/common/var-lib-docker` with `nofail`, and `snap.docker.dockerd.service` lacks `RequiresMountsFor=/var/snap/docker/common/var-lib-docker`. Whenever `/dev/xvdb1` takes >2s to `fsck` on boot, `snap.docker.dockerd` starts against the empty underlying directory on `/`, caches an empty container/volume state in memory, and never sees the bind mount that lands 14 seconds later.
2. **Dual Docker daemons:** Both apt `docker.service` (v29.5.2) and snap `snap.docker.dockerd.service` (v29.8.0) are enabled and running on the same host, competing for `/run/docker.sock`.
3. **Underlying trigger:** A transient hypervisor/storage write I/O error on `/dev/xvdb` on 2026-12-06 19:04 forced `xvdb1` read-only, requiring the reboot and `fsck` that exposed the boot race.

## Prevention / Rule
**Guardrail:** Add a systemd drop-in for `snap.docker.dockerd.service` enforcing `RequiresMountsFor=/data /var/snap/docker/common/var-lib-docker` and disable/mask the competing apt `docker.service` + `docker.socket` units.

This prevents `dockerd` from ever starting before its bind-mounted data root is mounted (eliminating the empty-daemon boot race after `fsck`), and guarantees only one Docker daemon owns `/run/docker.sock`.

## Solution

### Immediate Fix
Do **not** run `docker compose up` while `dockerd` holds the pre-mount empty volume metadata. Instead, stop/disable the competing apt `docker.service` and restart `snap.docker.dockerd.service` now that `/var/snap/docker/common/var-lib-docker` is mounted:

```bash
sudo systemctl stop docker.service docker.socket
sudo systemctl disable docker.service docker.socket
sudo systemctl restart snap.docker.dockerd.service
docker ps -a
docker volume ls
```

### Long-term Fix
1. Add systemd drop-in `/etc/systemd/system/snap.docker.dockerd.service.d/wait-for-data-mount.conf`:
   ```ini
   [Unit]
   RequiresMountsFor=/data /var/snap/docker/common/var-lib-docker
   After=var-snap-docker-common-var\x2dlib\x2ddocker.mount
   ```
   Then `sudo systemctl daemon-reload`.
2. Clean up the stray files created under the unmounted `/var/snap/docker/common/var-lib-docker` mountpoint on `/` during the next maintenance window.
3. Monitor Xen/hypervisor storage health for `/dev/xvdb` (investigate the 2026-12-06 19:04 write I/O error with infrastructure team).

## Prevention
- [ ] Add `RequiresMountsFor` systemd drop-in for `snap.docker.dockerd.service`
- [ ] Disable/mask competing apt `docker.service` and `docker.socket`
- [ ] Alert on `/dev/xvdb1` read-only remounts and failed/0-byte nightly DB backups
- [ ] Verify backup script exits non-zero and alerts when `pg_dump` fails (instead of logging "Backup created" for a 20-byte empty gzip)

## Related Issues
- Nightly backup script `~/backup_db.sh` silently logged `Backup created` despite `exec /usr/bin/sh: input/output error` producing a 20-byte `.sql.gz`.

## References
- `tesc-prod:/etc/fstab`
- `tesc-prod` `journalctl -b -1` and `journalctl -b 0`

---

**Resolved By:** Antigravity (diagnosis); pending sudo execution by operator
**Time to Resolution:** ~5 minutes to root cause
