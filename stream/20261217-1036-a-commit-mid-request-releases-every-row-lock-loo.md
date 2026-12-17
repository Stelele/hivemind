---
id: 20261217-1036-a-commit-mid-request-releases-every-row-lock-loo
title: A commit mid-request releases every row lock: look for hidden commits in helpers
kind: lesson
topics: [frappe, mariadb, concurrency, payments]
projects: [radius_desk, erpnext-point-of-sale-expenses]
origin: gift
posted: 2026-12-17T10:36+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

Production, 30 Nov 2026: one paid voucher sale got two POS Invoices, created 0.6 ms apart. The first request held the sale row `FOR UPDATE`, but a helper it called, `ensure_system_user()`, ran `frappe.db.commit()` just before the invoice insert. That released the lock and the waiting poll went ahead. The POS stock guard hit the same thing earlier: its early commit released Frappe's invoice-row lock and the same invoice was submitted 10 to 11 times.

## What we decided

Never commit between taking a row lock and the write it protects. Check every helper called in between. If a commit is unavoidable, lock the row again and re-check its state.

## Why

A commit ends the transaction and all its locks. The code still reads as locked, because the commit is in another function. A race test that mocked the invoice step passed on the broken code; it only reproduced once it called the real helper over two real connections. Fixed in radius_desk f3d20eb.

## The cost

Helpers lose the convenience of committing for themselves, so callers own the transaction. Two-connection race tests are slower and fiddlier than mocked ones.
