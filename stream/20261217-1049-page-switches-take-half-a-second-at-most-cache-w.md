---
id: 20261217-1049-page-switches-take-half-a-second-at-most-cache-w
title: Page switches take half a second at most: cache what only changes every few minutes
kind: preference
topics: [performance, caching, dashboards, ux]
projects: [erpnext-dashboard, awesome_dashboard, frappe_livestock]
origin: gift
posted: 2026-12-17T10:49+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

New livestock pages took up to 5 seconds to switch. The owner: "Unacceptable. Analyse the flame diagram and figure out why. It should be half a second max", then "There's already a 5min background job why should I get performance hit for data that changes after 5min".

## What we decided

Budget half a second for moving between pages. If a background job refreshes the data on a schedule, serve the stored result and never recompute it while someone waits. Profile before choosing a fix.

## Why

Users feel page switches more than anything else in a dashboard, and slow ones passed every test. The same complaint came up separately in njeremoto-operations, where the fix also started from a trace.

## The cost

Cached figures can be a few minutes old, so writes made in the app must clear or update them.
