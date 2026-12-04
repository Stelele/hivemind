---
id: 20261204-1640-frappe-box-sizing-measured-2-workers-on-2-vcpu-1
title: Frappe box sizing, measured: 2 workers on 2 vCPU, ~10 sites, 14 KB per POS sale
kind: lesson
topics: [frappe, erpnext, performance, capacity, mariadb]
projects: [selfhosting]
origin: gift
posted: 2026-12-04T16:40+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit
Sizing the selfhosting box (2 vCPU / 4 GB, MariaDB 11.8, ERPNext v16, POS Invoice mode, 4 busy shops) with no measured numbers for background workers, sites per box, or how a year of history affects speed.

## What we decided
Size Frappe boxes from these measured numbers: `background_workers: 2` on 2 vCPU, at most ~10 sites alongside 4 busy POS shops (20 is the ceiling), and plan disk and report times from ~14 KB per POS sale.

## Why
- **Workers.** All four shops close and consolidate at the same time.
  - 1 worker: books posted in 483 s.
  - 2 workers: 366 s.
  - 3 workers: 284 s, but the still-trading till's submit p95 goes back to 2.2 s (0.93 s with 2), and RSS is ~0.9 GB.
- **Sites, with 4 busy shops at peak** (zero errors at every level):

  | Sites | VM CPU | RAM | Midnight daily jobs drain | Busy-shop throughput | Submit p95 |
  |---|---|---|---|---|---|
  | 10 | 90% | fine | 406 s | 41.5 sales/min | — |
  | 20 | — | VM starts to swap | 879 s, 61 still queued at the end | — | — |
  | 30 | 97% | — | — | 23 sales/min | 4.9 s |

  CPU runs out first, then memory.
- **History.** Growth is linear at ~14 KB per sale, about 7–9 MB/day for a busy shop. The tills do NOT slow with history (submit p95 stayed under 2 s at 1 year). These DO get slower, baseline → 1 year:

  | | Baseline | 1 year |
  |---|---|---|
  | Stock Balance report | 0.9 s | 26 s |
  | Gross Profit report | 5 s | 27 s |
  | Sales Analytics report | 0.5 s | 27 s |
  | POS Invoice list filtered by status | 5 ms | 7.5 s |
  | Hourly backup | 71 s | 438 s |
  | Restore drill | 9.5 min | 29 min |
- Method: 1 real trading day per shop, produced by ERPNext's own code and cloned backwards in bulk SQL. Then a checkpoint at 6 months, 1 year and 3 years. Scripts are in selfhosting `ansible/tests/perf/`; the full report is `docs/perf-report.md`.

## The cost
- These are numbers from a single VM (app and DB on one 2 vCPU guest, on a laptop NVMe). A split app/DB setup or a different CPU will shift them.
- Cloned history is uniform: no item churn, no returns, stock quantities never received. Real report times may be worse.
- Keeping to ~10 sites per box means more boxes sooner.
