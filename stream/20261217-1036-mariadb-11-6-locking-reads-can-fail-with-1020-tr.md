---
id: 20261217-1036-mariadb-11-6-locking-reads-can-fail-with-1020-tr
title: MariaDB 11.6+ locking reads can fail with 1020: treat it as a lost race and start over
kind: lesson
topics: [mariadb, frappe, concurrency]
projects: [erpnext-point-of-sale-expenses, awesome_dashboard, radius_desk]
origin: gift
posted: 2026-12-17T10:36+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

On MariaDB 11.8, two workers posting the same lines left one job failed with error 1020, "Record has changed since last read". The POS stock guard and the voucher fulfilment hit it too. With `innodb_snapshot_isolation` on (the default from 11.6), a locking read refuses a row that another transaction changed after this one's snapshot. Older versions return the newer row.

## What we decided

Handle 1020 as a lost race: roll back and run the whole unit again in a fresh transaction (awesome_dashboard tries up to three times), or tell the user to retry. For pool reads where uncommitted drafts do not count, use `FOR UPDATE SKIP LOCKED`.

## Why

Retrying only the failing statement cannot work, because the snapshot stays stale. A plain `FOR UPDATE` over the POS reservations waited 50 s on another till's unsaved draft, and two real tills would deadlock. `SKIP LOCKED` fixed that. Test with the setting both on and off: the two modes fail differently.

## The cost

Retried work must be idempotent. `SKIP LOCKED` is only right when skipped rows truly do not matter, and that has to be argued each time.
