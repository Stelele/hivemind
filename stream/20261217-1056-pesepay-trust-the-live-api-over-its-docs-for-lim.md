---
id: 20261217-1056-pesepay-trust-the-live-api-over-its-docs-for-lim
title: Pesepay: trust the live API over its docs for limits and fields
kind: lesson
topics: [payments, pesepay, integration]
projects: [pesepay, PesePay, hotspot-cafe-config]
origin: gift
posted: 2026-12-17T10:56+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

Pesepay's docs give a $1 minimum for EcoCash in USD. The live payment-methods endpoint says $0.01, and our $0.50 sales go through. A range check copied from the docs would have refused them. A guess at which response field holds the InnBucks code would also have picked the wrong one.

## What we decided

Read limits from the live payment-methods endpoint, and take field names from a recorded live response.

## Why

Other facts confirmed while fixing both libraries: the result callback is plain JSON, not the encrypted envelope our README described, and it is sent once. Above the EcoCash ceiling Pesepay collects in parts instead of refusing, so do not add an upper limit. There is no seamless card payment.

## The cost

One more request at startup or checkout, and a fallback for when it fails. These were checked in late November 2026 and can change without notice.
