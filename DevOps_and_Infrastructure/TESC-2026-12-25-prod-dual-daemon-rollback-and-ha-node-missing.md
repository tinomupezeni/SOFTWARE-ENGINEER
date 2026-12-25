# Production Image Rollback, Missing HA Node, and Missing Mount-Race Drop-In After Dual-Daemon Fix

**Date:** 2026-12-25
**Project:** TESC
**Environment:** Production (`tesc-prod`, `10.50.200.35`)
**Severity:** High
**Status:** Investigating

## Summary
After the 2026-12-07 dual-Docker-daemon incident on `tesc-prod`, the competing apt `docker.service` and `docker.socket` units were stopped/disabled and `snap.docker.dockerd.service` (v29.8.0) became the sole active engine. However, the newer application images (`c92dae1` and `9a6636d`) and the HA database containers (`tesc-ha-db` / `pg-prod` and `tesc-etcd`) lived under the apt Docker engine (`/var/lib/docker -> /data/docker/docker`) and are absent from snap Docker. As a result, `tesc-prod` is silently running older Nov 11 images (`fb2ad45` on blue, `4b2edec` on green), the HA cluster is degraded to a single Patroni node (`pg-staging`) with 2/3 etcd health, and the systemd `RequiresMountsFor` drop-in recommended on Dec 7 was never created.

## Symptoms
- Live `blue` containers run `fb2ad45` (Nov 11) even though `/home/user/Documents/TESC-main` is at `c92dae1` (Nov 16) and `.sha_blue` claims `c92dae1`.
- Live `green` containers run `4b2edec` (Nov 11) even though `.sha_green` claims `9a6636d`.
- `c92dae1` (and `a97d8a5`, `2224098`, `9a6636d`, `c26648b` — including all 4 demo-institution report-hiding commits) are silently not running in production.
- `tesc-ha-db` and `tesc-etcd` do not exist in `docker ps -a` on `tesc-prod`.
- From `tesc-staging`, `patronictl` logs `Connection refused` to `http://10.50.200.35:2379`, `etcdctl endpoint health` reports an unhealthy cluster (`10.50.200.35:2379` unreachable; only `10.50.1.37` and `10.50.14.12` healthy), and Patroni `tesc-cluster` lists only 1 member (`pg-staging`, Leader, TL 4).
- `/etc/systemd/system/snap.docker.dockerd.service.d/` does not exist, leaving the Dec 7 boot mount-race vulnerability unmitigated.

## Environment Details
- **Server/Host:** `tesc-prod` (`user-HVM-domU`, `10.50.200.35`) and `tesc-staging` (`10.50.1.37`)
- **Services Affected:** `backend-{blue,green}`, `celery-worker-{blue,green}`, `frontend-client-v2-{blue,green}`, `frontend-admin-v2-{blue,green}`, `tesc-ha-db`, `tesc-etcd`
- **Related Components:** `snap.docker.dockerd.service`, `docker.service` (inactive), `/var/snap/docker/common/var-lib-docker`, `/var/lib/docker -> /data/docker/docker`, `.sha_blue`, `.sha_green`
- **Time First Observed:** 2026-12-25 15:28 CAT (following Dec 7 engine switch)

## Investigation Steps

### 1. Initial Diagnosis
Inspected systemd Docker services, `docker ps -a`, repo markers, and running images on `tesc-prod`, plus Patroni/etcd cluster state from `tesc-staging`.

### 2. Root Cause Analysis
```bash
# On tesc-prod:
systemctl is-active docker.service docker.socket snap.docker.dockerd.service
ls -la /etc/systemd/system/snap.docker.dockerd.service.d/
docker info | grep -E "Docker Root Dir|Server Version|Containers|Images"
docker ps -a --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"
docker images | grep -E "c92dae1|9a6636d|patroni|etcd|haproxy"
ls -la /var/lib/docker
cd /home/user/Documents/TESC-main && git log -n 5 --oneline && cat active_color .sha_blue .sha_green

# On tesc-staging:
docker exec tesc-ha-db patronictl -c /etc/patroni/patroni.yml list
docker exec tesc-etcd etcdctl endpoint health --endpoints=http://10.50.1.37:2379,http://10.50.200.35:2379,http://10.50.14.12:2379
```

### 3. Key Findings
- `snap.docker.dockerd.service` is `active` (`Docker Root Dir: /var/snap/docker/common/var-lib-docker`, 15 containers, 475 images); `docker.service` and `docker.socket` are `inactive`.
- `/var/lib/docker -> /data/docker/docker` still exists as a symlink to the apt Docker data root.
- Snap Docker contains **none** of `c92dae1`, `9a6636d`, `tesc-patroni`, `etcd`, or `haproxy` images.
- Running container images on `tesc-prod`:
  - Blue: `tesc-backend-blue:fb2ad45`, `tesc-main-blue:fb2ad45`, `tesc-inst-blue:fb2ad45` (Nov 11: `fix(students): a superseded enrolment's archived status shouldn't still say Active`).
  - Green: `tesc-backend-green:4b2edec`, `tesc-main-green:4b2edec`, `tesc-inst-green:4b2edec` (Nov 11: `fix(students): TC Program resolution checks Department/Cluster cell against Program names`).
  - Legacy pre-blue-green stack: `tesc-main-{backend,celery-worker,frontend-client-v2,frontend-admin-v2}-1` on `tinotenda762/tesc-*:fcf6985`.
- Repo HEAD `/home/user/Documents/TESC-main` is detached at `c92dae1`, `.sha_blue=c92dae1`, `.sha_green=9a6636d`, `active_color=blue`, `.cutover_from=green`.
- Commit gap missing from live blue (`fb2ad45`): `a97d8a5` (`feat(iseop): Student ID is now optional on bulk upload`) and `2224098`, `9a6636d`, `c26648b`, `c92dae1` (hiding demo/sales institutions from aggregates, pickers, Report Studio, and analysis/regional/innovation stats).
- HA cluster state from `tesc-staging`:
  - `http://10.50.1.37:2379` healthy (`3.84ms`).
  - `http://10.50.14.12:2379` healthy (`889.83ms`).
  - `http://10.50.200.35:2379` unhealthy (connection refused).
  - Patroni `tesc-cluster` (`7711709056100020256`) shows only `pg-staging` (`10.50.1.37:5433`, Leader, running, TL 4).
- `/etc/systemd/system/snap.docker.dockerd.service.d/` does not exist, so the Dec 7 `RequiresMountsFor=/data /var/snap/docker/common/var-lib-docker` drop-in was never installed.
- Note: live production DB (`tesc-main-db-1`) is unaffected and healthy (`118,251` students, `30` institutions).

## Root Cause
Two Docker daemons (`apt` using `/var/lib/docker -> /data/docker/docker` and `snap` using `/var/snap/docker/common/var-lib-docker`) previously ran on `tesc-prod`. Builds and container launches performed between Nov 11 and Nov 24 (including blue/green deploys to `9a6636d`/`c92dae1` and HA cluster deployment of `tesc-etcd`/`tesc-ha-db`) landed in the apt Docker daemon's storage rather than snap Docker's storage. When apt Docker was deactivated after the Dec 7 incident, the host reverted cleanly to snap Docker's Nov 11 container snapshot with no drift check flagging that live image tags no longer matched `.sha_blue`/`.sha_green` or that the HA containers vanished.

## Prevention / Rule
**Guardrail:** Add a post-deploy and watchdog check (`tesc_watchdog.sh`) that compares running `backend-{blue,green}` / `frontend-*-{blue,green}` image tags against `.sha_blue` and `.sha_green` and asserts `tesc-etcd` and `tesc-ha-db` are running, paired with the `RequiresMountsFor=/data /var/snap/docker/common/var-lib-docker` systemd drop-in for `snap.docker.dockerd.service`.

Checking actual container image tags against the recorded SHA markers turns silent image rollbacks into immediate alerts, and the systemd drop-in prevents the snap Docker boot mount race from recurring on reboot.

## Solution

### Immediate Fix
Pending explicit user approval (no mutations performed during this audit):
1. Rebuild and deploy the inactive color (`green`) from `c92dae1` (and then cut over / update `blue` once verified), verifying container image tags match `.sha_blue` / `.sha_green`.
2. Rebuild/restart `tesc-etcd` and `tesc-ha-db` (`pg-prod`) under snap Docker from `~/tesc-ha` so `tesc-cluster` regains 3/3 etcd quorum and replication standby.
3. Install `/etc/systemd/system/snap.docker.dockerd.service.d/wait-for-data-mount.conf`:
   ```ini
   [Unit]
   RequiresMountsFor=/data /var/snap/docker/common/var-lib-docker
   After=var-snap-docker-common-var\x2dlib\x2ddocker.mount
   ```
   and run `sudo systemctl daemon-reload`.

### Long-term Fix
1. Confirm `docker.service` and `docker.socket` remain masked and reconcile/archive stale data in `/data/docker/docker` only after verifying nothing needed remains there.
2. Extend `tesc_watchdog.sh` to check:
   - Running container image tags match `.sha_blue` and `.sha_green`.
   - `tesc-etcd` and `tesc-ha-db` are `running`.
3. Retire the stale pre-blue-green `tesc-main-*` (`fcf6985`) containers once confirmed unused.

## Prevention
- [ ] Rebuild/deploy `c92dae1` under snap Docker and verify live image tags match `.sha_blue` / `.sha_green`
- [ ] Recreate `tesc-etcd` and `tesc-ha-db` on `tesc-prod` and confirm 3/3 etcd health and Patroni replica sync
- [ ] Create `/etc/systemd/system/snap.docker.dockerd.service.d/wait-for-data-mount.conf` and run `systemctl daemon-reload`
- [ ] Extend `tesc_watchdog.sh` with image-SHA parity and HA container checks
- [ ] Plan removal of stale apt Docker storage after verification

## Related Issues
- `DevOps_and_Infrastructure/TESC-2026-12-07-prod-docker-mount-race-and-dual-daemon.md`
- `DevOps_and_Infrastructure/TESC-2026-11-02-green-marker-hides-mixed-image-commits.md`
- `DevOps_and_Infrastructure/TESC-2026-11-07-green-artifact-identity-drift.md`
- `reports/TESC-2026-11-24-ha-database-cluster-implementation-report.md`

## References
- `tesc-prod:/home/user/Documents/TESC-main/.sha_blue`, `.sha_green`, `active_color`
- `tesc-prod:~/tesc-ha/`
- `tesc-prod` and `tesc-staging` inspection output on 2026-12-25

---

**Resolved By:** Pending user approval (discovered by Antigravity)
**Time to Resolution:** Unresolved (open)
