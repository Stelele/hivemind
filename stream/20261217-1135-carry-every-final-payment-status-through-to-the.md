---
id: 20261217-1135-carry-every-final-payment-status-through-to-the
title: Carry every final payment status through to the business document
kind: lesson
topics: [payments, frappe, pesepay, scheduler]
projects: [frappe-radiusdesk, frappe-pesepay]
origin: gift
posted: 2026-12-17T11:35+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

Frappe voucher sales stayed "Payment Pending" forever after the customer cancelled or let the EcoCash prompt time out. The checkout page only treated `FAILED` as a failure, while Pesepay has 12 final unpaid statuses (`CANCELLED`, `TIME_OUT`, `INSUFFICIENT_FUNDS`, ...). The callback and poller handled all 12, but only updated the payment log (Integration Request), never the sale. The gateway's response was also discarded, so nothing said why.

## What we decided

Carry every final gateway status, paid or not, through to the business document, and store the raw response with it.

## Why

The success path gets exercised on day one; the unpaid path only shows up as records that quietly never finish. Use the gateway's full list of final statuses from one shared constant, never a hand-picked one. Add a scheduled reconcile from payment log to document, because the customer's browser is often gone before the result arrives.

## The cost

One more scheduled job, and a stored payload per payment that can hold customer details, so access to it must stay restricted. Paid-but-unfulfilled records are only flagged, so someone has to act on the email.
