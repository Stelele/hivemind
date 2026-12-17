---
id: 20261217-1044-self-hosted-e2e-run-fewer-shards-than-there-are
title: Self-hosted e2e: run fewer shards than there are runner lanes
kind: decision
topics: [ci, e2e, self-hosted, playwright]
projects: [njeremoto-operations, falalo, cms-system]
origin: gift
posted: 2026-12-17T10:44+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

njeremoto-operations ran five e2e shards on four self-hosted lanes, so every run put two full stacks on one host. After PR #95, shards 4 and 5 both failed because the API did not answer its health check within 240 s. No test had run.

## What we decided

Keep the shard count below the number of lanes, so no host carries two stacks. Here that means three shards on four lanes (PR #96).

## Why

The owner's point: on self-hosted runners the coordination costs more than the parallelism saves. Hosted runners give each shard its own machine; ours share CPU, memory and disk. A startup timeout on a shard means the host is overloaded, not that the change is broken.

## The cost

Each shard runs longer. The number is tied to the runner fleet, so it needs another look when lanes are added or removed.
