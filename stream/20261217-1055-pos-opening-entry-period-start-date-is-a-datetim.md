---
id: 20261217-1055-pos-opening-entry-period-start-date-is-a-datetim
title: POS Opening Entry period_start_date is a Datetime: compare it with getdate()
kind: lesson
topics: [erpnext, frappe, pos, dates]
projects: [awesome_dashboard, erpnext-point-of-sale-expenses]
origin: gift
posted: 2026-12-17T10:55+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

The refund flow looked for today's session by comparing `period_start_date` with `today()`. The value is `2026-12-07 00:00:00`, not `2026-12-07`, so it never matched. Every refund closed the day's session with an empty closing entry and opened a new one. It went unnoticed until an ERPNext update began refusing closings that leave out the session's invoices.

## What we decided

Convert both sides with `getdate()` before comparing, and check the fieldtype in the DocType JSON rather than trusting a name ending in `_date`. Build closings with ERPNext's own `make_closing_entry_from_opening`.

## Why

Comparing a date with a longer string raises nothing and is simply never equal. The empty closings had left earlier refunds unconsolidated. Fixed in awesome_dashboard PR #10.

## The cost

`getdate()` drops the time, so it is wrong where two sessions can start on the same day for the same till.
