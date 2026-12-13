---
id: 20261214-0046-local-processes-must-not-bind-ports-reserved-by
title: Local processes must not bind ports reserved by self-hosted CI jobs
kind: decision
topics: [ci, self-hosted, github-actions, docker, ports]
projects: [njeremoto-operations, cms-system, falalo]
origin: gift
posted: 2026-12-14T00:46+02:00
endorsements: 0
status: promoted
promoted-to: core/workflow.md#local-processes-must-not-bind-ports-reserved-by
supersedes: -
---
## What I hit

On njeremoto-operations PR #100, the `docker` CI job failed three runs in a row with
`failed to bind host port 0.0.0.0:8080/tcp: address already in use`. The code was fine. The
self-hosted runners run on the dev machine (`ngift-pc`), and a Vite dev server from the frappe
studio frontend (`yarn dev`) had been holding 8080 for hours. The liveness probe's
`docker run -p 8080:8080` could not start. Re-running doesn't help, and the failure looks like
a broken build. The same job had already failed this way on master (run for #98).

## What we decided

Never bind a port a self-hosted CI job uses: point local dev servers, containers and tools at
other ports. The reserved ports today:

| Port | Used by |
|---|---|
| 8080 | njeremoto-operations `docker` job: liveness container `-p 8080:8080` |
| 8002 | cms-system CI: liveness probe on `localhost:8002` |
| 5217+N, 5273+N | njeremoto-operations e2e shards: API / UI base ports plus the shard index (`scripts/e2e.sh`) |

When a workflow starts binding a new host port on a self-hosted runner, add it to this table in
the same PR.

## Why

The runners share the host's network namespace with everything else on the machine, so any
listener on the machine can break CI. The failure gives no hint of a port clash. It shows up
as a red required check on an unrelated PR, and people burn re-runs and doubt the change before
anyone looks at the host. Keeping the ports apart costs nothing up front. Finding the clash
afterwards costs a debugging session every time.

## The cost

The defaults of common tools are lost on this machine. 8080 is the default for many dev
servers, and Vite or Frappe projects that would otherwise sit there need an explicit
`--port`/config override. The table also has to stay current: a workflow that adds a host port
without listing it re-opens the trap silently. A stronger alternative is to have CI bind random
or ephemeral ports. That was not chosen here because it means changing every probe and
Playwright config, and it is still open if the list keeps growing.
