# Active Cryptominer Compromise on tesc-staging VM

**Date:** 2026-12-25
**Project:** TESC
**Environment:** Staging / HA Backup VM (`tesc-staging`, `10.50.1.37`)
**Severity:** Critical
**Status:** Investigating

## Summary
During a routine SSH health check of `tesc-staging` (`10.50.1.37`), an active cryptominer/malware process (`PID 815`, `/var/tmp/8a2b94b4/2961d3ad`) was discovered consuming `399%` CPU and `2.47 GB` RSS (`15.1%` memory) continuously since `Dec 07`, with an established outbound TLS connection to `85.11.167.190:443` and persistent crontab entries executing helper binaries from `/var/tmp/8a2b94b4/`. Four user-owned staging directories exist under `/var/tmp/` dating back to `Nov 02`. `tesc-prod` (`10.50.200.35`) was inspected and showed no signs of this compromise. Remediation is pending explicit user approval.

## Symptoms
- Sustained high CPU load on `tesc-staging`: load average `4.13, 4.09, 4.02` despite the VM being idle / backup-only.
- Single process `2961d3ad` (`PID 815`, owned by `user`) consuming `399%` CPU (`103898:54` accumulated CPU time since `Dec 07`) and `2468876` KB RSS (`15.1%` RAM).
- Root disk `/` (`/dev/xvda3`) on `tesc-staging` is at `87%` utilization (`103G/125G`, `17G` free).

## Environment Details
- **Server/Host:** `tesc-staging` (`User`, `10.50.1.37`)
- **Services Affected:** Host OS (`user` account), potentially co-located HA DB/etcd/Redis/backup services on `10.50.1.37`
- **Related Components:** `/var/tmp/8a2b94b4/`, `/var/tmp/{70c5e747,d8e4f059,fb94029e}`, `user` crontab, `tesc-redis-1` (`0.0.0.0:6379`)
- **Time First Observed:** Earliest dropped `/var/tmp/` directory dated `2026-11-02 09:14`; active binary started `2026-12-07`; discovered `2026-12-25 15:29 CAT`.

## Investigation Steps

### 1. Initial Diagnosis
Inspected running processes on `tesc-staging` after SSH key access was restored, noticing the `4.13` load average.

### 2. Root Cause Analysis
Checked top CPU processes, `/proc/815`, active TCP sockets, `user` crontab, `/var/tmp/`, user systemd units, shell startup files, and `~/.ssh/authorized_keys`, then ran equivalent checks on `tesc-prod`.

```bash
ps aux --sort=-%cpu | head -n 12
ls -la /proc/815/exe /proc/815/cwd
tr "\0" " " < /proc/815/cmdline
ss -tpn | grep "pid=815"
crontab -l
ls -la /var/tmp /var/tmp/8a2b94b4
ls -la ~/.config/systemd/user/default.target.wants/
awk '{print $1, $3}' ~/.ssh/authorized_keys
tail -n 10 ~/.bashrc ~/.profile
```

### 3. Key Findings
- **Active process:** `PID 815` (`user`, `399% CPU`, `15.1% MEM` / `2468876` KB RSS, running since `Dec 07`, `103898:54` CPU time) executing `/var/tmp/8a2b94b4/2961d3ad` (`2,322,536` bytes, mtime `Nov 26 14:58`).
- **Outbound C2/pool connection:** `ESTAB 10.50.1.37:36772 -> 85.11.167.190:443` owned by `("2961d3ad",pid=815,fd=15)`.
- **Dropped directories in `/var/tmp/` (all owned by `user`):**
  - `fb94029e` (`Nov 02 09:14`)
  - `70c5e747` (`Nov 02 18:18`)
  - `d8e4f059` (`Nov 02 18:27`)
  - `8a2b94b4` (`Dec 07 14:19`) — contains `2961d3ad` (`2,322,536` bytes), `7baf1cb2` (`768,552` bytes), and `.c` (`241` bytes, mtime `Dec 25 15:30`).
- **Persistence via `user` crontab:**
  - `@daily /var/tmp/8a2b94b4/./7baf1cb2 > /dev/null 2>&1 & disown`
  - `@reboot /var/tmp/8a2b94b4/./7baf1cb2 > /dev/null 2>&1 & disown`
  - `* * * * * /var/tmp/8a2b94b4/./7baf1cb2 > /dev/null 2>&1 & disown`
  - `@monthly /var/tmp/8a2b94b4/./7baf1cb2 > /dev/null 2>&1 & disown`
  - `*/30 * * * * /var/tmp/8a2b94b4/./.c > /dev/null 2>&1 & disown`
- **Other persistence surfaces checked on `tesc-staging`:**
  - `~/.ssh/authorized_keys` contains 5 known keys (`tino@archlinux` ed25519, `tino@archlinux` rsa, `gemini-cli@scalar-eye`, `shadowe@garden`, `partner-name`).
  - `~/.bashrc`, `~/.profile`, and `~/.config/systemd/user/default.target.wants/` (only `snap.snapd-desktop-integration.snapd-desktop-integration.service`) appear clean.
- **Contributing exposure:** `tesc-redis-1` on `10.50.1.37` is bound to `0.0.0.0:6379` (`[::]:6379`) with no authentication (same class of exposure previously logged on `tesc-prod` in `TESC-2026-11-05-redis-exposed-no-auth-and-stale-pre-bluegreen-stack.md`). `tesc-etcd` is also bound to `0.0.0.0:2379-2380`.
- **`tesc-prod` (`10.50.200.35`) comparison:** Clean. Normal CPU usage (`gnome-shell` 5.6%, `sshd` 1.0%, `dockerd` 0.1%), `/var/tmp/` contains only `systemd-private-*` directories, `user` crontab contains only `backup_db.sh`, `backup_to_staging.sh`, and `tesc_watchdog.sh`, and `~/.ssh/authorized_keys` contains 5 known keys (`tino@archlinux` x2, `user@User`, `shadowe@garden`, `partner-name`).

## Root Cause
Initial entry vector is still under investigation (not yet confirmed from auth/service logs). Candidate vectors include the unauthenticated Redis instance exposed on `0.0.0.0:6379`, password-based SSH access (enabled on the VM), or another exposed legacy service on `10.50.1.37`. Once code execution under `user` was achieved, the payload staged binaries in `/var/tmp/<hex>/` and installed a multi-schedule `user` crontab for persistence.

## Prevention / Rule
**Guardrail:** Mount `/var/tmp` and `/tmp` with `noexec,nosuid,nodev` in `/etc/fstab`, and restrict Redis/etcd/Postgres ports to internal/private interfaces only (no `0.0.0.0:6379` publish) with `requirepass` enabled.

`noexec` prevents arbitrary dropped binaries in world-writable temp directories from executing directly, and removing public/unauthenticated `0.0.0.0:6379` Redis exposure closes the highest-risk unauthenticated remote-execution path.

## Solution

### Immediate Fix
Pending explicit user approval (no mutations performed during this audit):
1. Remove the 5 malicious entries from `user` crontab (`crontab -e`).
2. Terminate `PID 815` (`kill -9 815`) and verify no respawn occurs.
3. Preserve hashes/metadata for forensics if desired, then remove `/var/tmp/{8a2b94b4,70c5e747,d8e4f059,fb94029e}`.
4. Block outbound traffic to `85.11.167.190` and audit `/var/log/auth.log`, `last`, and Docker container logs to determine initial access vector.
5. Check whether `user` has passwordless `sudo` or root compromise was possible; inspect root crontab and `/etc/cron*` as well.

### Long-term Fix
1. Rotate `user` VM password, inspect/rotate any secrets or `.env` files stored on `tesc-staging`, and verify backup integrity before trusting snapshots stored on a compromised host.
2. Disable SSH password authentication (keys only) once all operators have keys installed.
3. Bind `tesc-redis-1` (and `tesc-main-redis-1` on `tesc-prod`) to Docker internal network only and enable `requirepass`.
4. Remount `/var/tmp` and `/tmp` with `noexec,nosuid,nodev`.
5. Add CPU/load and unauthorized-crontab monitoring to host alerting, and clean up disk usage (`/` is at `87%`).

## Prevention
- [ ] Clean malicious crontab entries, kill `PID 815`, remove `/var/tmp/{8a2b94b4,70c5e747,d8e4f059,fb94029e}`
- [ ] Audit initial entry vector (auth logs, Redis, exposed ports)
- [ ] Rotate VM password and check/rotate secrets accessible to `user`
- [ ] Remove `0.0.0.0:6379` binding on Redis and enable authentication
- [ ] Mount `/var/tmp` and `/tmp` with `noexec,nosuid,nodev`
- [ ] Add watchdog/alert for sustained high CPU, unexpected `crontab` changes, and outbound connections to unknown IPs
- [ ] Investigate `tesc-staging` `/` disk usage (`87%`)

## Related Issues
- `DevOps_and_Infrastructure/TESC-2026-11-05-redis-exposed-no-auth-and-stale-pre-bluegreen-stack.md`

## References
- `tesc-staging:/var/tmp/8a2b94b4/`
- `tesc-staging` `user` crontab and `ss -tpn` output from 2026-12-25 audit

---

**Resolved By:** Pending user approval (discovered by Antigravity)
**Time to Resolution:** Unresolved (open)
