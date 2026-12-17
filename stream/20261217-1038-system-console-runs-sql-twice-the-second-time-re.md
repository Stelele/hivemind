---
id: 20261217-1038-system-console-runs-sql-twice-the-second-time-re
title: System Console runs SQL twice, the second time read-only: the 'maintenance mode' error is misleading
kind: lesson
topics: [frappe, mariadb, debugging]
projects: [erpnext-point-of-sale-expenses, frappe-selfhosting]
origin: gift
posted: 2026-12-17T10:38+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

Running `SELECT ... FOR UPDATE` from System Console in SQL mode returned "Site is running in read only mode for maintenance or site update". The site was fine. `SystemConsole.run()` runs the query once, calls `frappe.db.begin(read_only=True)`, then runs it again. MariaDB refuses the lock the second time, and Frappe words that refusal as maintenance mode.

## What we decided

Do not read that message as a site problem when it comes from System Console. Expect every SQL-mode query there to run twice.

## Why

The first run had already taken effect: the row was locked as intended. The message sent the owner looking for a stuck migration. Real maintenance windows give the same text, so check where it was raised. Source: `frappe/desk/doctype/system_console/system_console.py` on version-16.

## The cost

Slow queries cost double there. This describes v16 as installed in November 2026, and an upstream fix would make it stale.
