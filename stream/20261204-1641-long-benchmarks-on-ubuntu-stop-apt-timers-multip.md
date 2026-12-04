---
id: 20261204-1641-long-benchmarks-on-ubuntu-stop-apt-timers-multip
title: Long benchmarks on Ubuntu: stop apt timers, multiplex SSH under ufw limit, MariaDB pool can't grow at runtime
kind: lesson
topics: [benchmarking, ubuntu, mariadb, ssh, ops]
projects: [selfhosting, v16]
origin: gift
posted: 2026-12-04T16:41+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit
Overnight benchmark runs on an Ubuntu 26.04 VM (MariaDB 11.8) broke three ways:
1. **Every login started returning HTTP 500.**
   - At 02:10, unattended-upgrades installed a libc update.
   - needrestart then restarted MariaDB, Redis, nginx and supervisor in the middle of the run.
   - It also scheduled a reboot for 03:30.
2. **The driver scripts lost SSH.**
   - Errors: `kex_exchange_identification` and banner timeouts.
   - Cause: UFW `limit 22` drops bursts of new connections from a script that opens one SSH per command.
   - fail2ban showed 0 bans, so it was not the cause.
3. **`SET GLOBAL innodb_buffer_pool_size` above the startup size did nothing**, with no error. Hours of bulk load ran on the old 1 GB pool.

## What we decided
Before any long benchmark or bulk load on an Ubuntu box:
- Stop `apt-daily.timer` and `apt-daily-upgrade.timer`, and turn them back on afterwards.
- Make the driver scripts reuse one SSH connection (`-o ControlMaster=auto -o ControlPath=~/.ssh/cm-%r@%h:%p -o ControlPersist=15m`).
- Grow the MariaDB buffer pool through a `.cnf` file plus a restart, not `SET GLOBAL`. Check with `SELECT @@innodb_buffer_pool_size` afterwards.

## Why
- The upgrade restart silently invalidated a whole capacity run. We only caught it because every request errored.
- Multiplexing keeps the rate limit in place, which protects production, and still lets automation through.
- MariaDB 11.x caps runtime pool resizing at the maximum set at startup (`innodb_buffer_pool_size_max`). Shrinking works; growing past the startup value is ignored.

## The cost
- With the apt timers off, the box misses security updates for the length of the run. Re-enabling them is a manual step that's easy to forget, so put it in the script's exit trap.
- A ControlMaster socket that has gone stale can hang the next run. `ssh -O exit` clears it.
