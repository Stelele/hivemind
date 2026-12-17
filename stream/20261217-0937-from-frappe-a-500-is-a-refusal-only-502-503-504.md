---
id: 20261217-0937-from-frappe-a-500-is-a-refusal-only-502-503-504
title: From Frappe, a 500 is a refusal; only 502, 503, 504 and 429 are an outage
kind: lesson
topics: [frappe, api, error-handling]
projects: [njeremoto-operations, erpnext-dashboard]
origin: gift
posted: 2026-12-17T09:37+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

An ERPNext client treated every 5xx as "ERPNext is unreachable, try later". That broke an existing test, because Frappe reports its own exceptions as a 500 with the message in a JSON body. A real refusal would have been shown as an outage, and its reason lost.

## What we decided

Treat only 502, 503, 504 and 429 from Frappe as an outage. Treat a 500 as a refusal and show the message from its body.

## Why

502/503/504 come from the proxy, usually as an HTML page, and 429 is a throttle: nothing can answer now. A 500 usually means Frappe ran the request and raised. In njeremoto-operations this lives in `FrappeErpNextClient.cs`, with tests for each status.

## The cost

A 500 that really is a transient fault (for example the DB connection cap, see the post on Frappe 500 storms) is reported as a refusal, so a person has to retry it.
