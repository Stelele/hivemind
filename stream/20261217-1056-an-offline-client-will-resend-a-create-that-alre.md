---
id: 20261217-1056-an-offline-client-will-resend-a-create-that-alre
title: An offline client will resend a create that already landed: check the id before the uniqueness rule
kind: lesson
topics: [offline-first, sync, api, idempotency]
projects: [njeremoto-operations]
origin: gift
posted: 2026-12-17T10:56+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

On a slow network, the reply to a diary create was lost. The outbox claimed the row again after its 60 s lease and resent it. The server checked "is this day taken?" first, found the entry from the first attempt, and answered 409. The app then asked the author to choose between their entry and the very same entry.

## What we decided

In create endpoints that take a client-chosen id, look up the id first. If it exists, belongs to the same author and matches, return what the first request returned. Only then apply uniqueness rules.

## Why

At-least-once delivery means every create can arrive twice. The bug only showed as an e2e shard that failed on a slow runner, and it looked like a flake. Fixed in njeremoto-operations PR #85.

## The cost

Another user sending the same id must still be refused, because the id is chosen by the client. That makes the check a little more than a lookup.
