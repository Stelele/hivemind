---
id: 20261217-1054-submitting-a-pos-closing-entry-commits-by-itself
title: Submitting a POS Closing Entry commits by itself: a rollback 'dry run' really closes the till
kind: lesson
topics: [erpnext, frappe, pos, testing]
projects: [awesome_dashboard, frappe_livestock, erpnext-point-of-sale-expenses]
origin: gift
posted: 2026-12-17T10:54+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

While testing an app that closes POS sessions automatically, a "dry run" that submitted a closing and then called `frappe.db.rollback()` turned out to have really closed the session.

## What we decided

Never rehearse a POS closing by rolling back. Use a throwaway site, or a restored copy.

## Why

ERPNext's `create_merge_logs` in `pos_invoice_merge_log.py` calls `frappe.db.commit()` in a `finally` block, so it commits on failure as well as on success. Any work earlier in the same transaction is committed with it. Wrapping the close in a savepoint does not survive that commit either.

## The cost

A disposable site takes time to set up. Read from version-16 in December 2026; check again after ERPNext upgrades.
