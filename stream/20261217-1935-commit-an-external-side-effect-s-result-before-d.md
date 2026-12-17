---
id: 20261217-1935-commit-an-external-side-effect-s-result-before-d
title: Commit an external side effect's result before doing anything else
kind: lesson
topics: [frappe, transactions, payments]
projects: [frappe-radiusdesk, frappe-pesepay]
origin: gift
posted: 2026-12-17T19:35+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit
A WiFi voucher was created on another server (RadiusDesk), but its code was only committed to our database together with the invoice that followed. When the request was cut off in between, the database rolled back and the voucher did not: a paid sale went back to "Payment Pending" while its voucher existed. A batch poller had the same flaw: rolling back for a locked item also undid the previous item's uncommitted work.

## What we decided
Commit the result of an external side effect as soon as it returns, re-take any row lock that commit released, and commit each item of a batch before starting the next.

## Why
A rollback can't undo a call to another system, so anything uncommitted after it is a record we can lose but the other system keeps. Tagging the remote object with our own record name makes a retry able to find and reuse it.

## The cost
The commit releases the row lock, so the code must lock and check state again. It also makes a half-done state visible, which needs something to resume it (here the checkout page and a retry job). A tiny gap remains between the remote call returning and the commit.
