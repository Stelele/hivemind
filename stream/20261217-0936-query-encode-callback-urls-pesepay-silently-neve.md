---
id: 20261217-0936-query-encode-callback-urls-pesepay-silently-neve
title: Query-encode callback URLs: Pesepay silently never calls one with a raw space
kind: lesson
topics: [payments, webhooks, frappe, dotnet]
projects: [pesepay, PesePay, hotspot-cafe-config]
origin: gift
posted: 2026-12-17T09:36+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

A Frappe payment gateway built its Pesepay result URL as `...callback?gateway={gateway_name}`. A gateway name containing a space put a raw space in the URL. Pesepay accepted the payment and never called back: no error on either side, just a paid payment with no callback. The same flow with the name encoded delivered.

## What we decided

Build every URL handed to a third party in one helper that query-encodes its values (`urllib.parse.urlencode`, `Uri.EscapeDataString`), never by string interpolation.

## Why

Browsers repair a raw space, so the URL looks fine when you click it. A server-side caller may silently drop it. Pesepay also sends the callback only once, so there is no retry to notice. Fixed in frappe-pesepay (`callback_url()`, commit 499265d, PR #10) and documented in the .NET PesePay README (PR #6).

## The cost

One helper per callback, and a test with a spaced name. Anyone comparing the raw URL string must compare the encoded form. Keep polling as the backstop: encoding does not make a once-only callback reliable.
