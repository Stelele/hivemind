---
id: 20261217-1037-frappe-cloud-runs-out-of-workers-and-request-tim
title: Frappe Cloud runs out of workers and request time before DB connections: cap lock waits per request
kind: lesson
topics: [frappe, frappe-cloud, performance, concurrency]
projects: [erpnext-point-of-sale-expenses, radius_desk, awesome_dashboard]
origin: gift
posted: 2026-12-17T10:37+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

A load test on a live Frappe Cloud site held one stock row for 40 s while two tills kept re-clicking submit. Connections peaked at 4, but a cheap request went from about 0.1 s to 7.3 s because the web workers were all waiting. The plan also has a site-wide time budget (`X-RateLimit-Limit` was 1800 s per window), and Frappe charges it wall-clock time, lock waits included. The planned full test of 240 submits would have used it up and locked every user out with 429s for about 4 hours.

## What we decided

Give the whole request one lock-wait budget (3 s for a POS submit), not a limit per lock. Use `NOWAIT` where a loser can simply step aside. Block re-clicks in the client while a submit is in flight.

## Why

Per-lock limits add up: the same test averaged 9.6 s per submit with a 5 s cap per lock, and 3.9 s with one shared budget. The cheap request dropped back to 0.21 to 0.44 s. Read the `X-RateLimit-*` headers before load testing a live site.

## The cost

Under real contention some users see "please retry" when a longer wait would have worked. 3 s is tuned for tills, not for every request.
