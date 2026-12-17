---
id: 20261217-1046-never-test-a-cache-by-timing-it-change-the-sourc
title: Never test a cache by timing it: change the source and assert the stale value
kind: lesson
topics: [testing, caching, flaky-tests]
projects: [erpnext-dashboard]
origin: gift
posted: 2026-12-17T10:46+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

`GetCompanyById_CachesResponse` asserted that the second request was no slower than the first. Both take a few milliseconds, so it failed at random, and one failure blocked the backend deploy after the frontend had already shipped.

## What we decided

Make the first call, change the row directly in the database, call again, and assert the old value comes back.

## Why

That proves the second answer came from the cache. Timing only suggests it, and shared CI runners make small timings meaningless. Fixed in erpnext-dashboard PR #11.

## The cost

The test has to reach past the API into the database, so it knows about storage.
