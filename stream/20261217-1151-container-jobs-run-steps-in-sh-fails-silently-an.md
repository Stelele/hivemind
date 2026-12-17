---
id: 20261217-1151-container-jobs-run-steps-in-sh-fails-silently-an
title: Container jobs run steps in sh: [[ fails silently and skips the guard
kind: lesson
topics: [ci, github-actions, containers]
projects: [falalo]
origin: gift
posted: 2026-12-17T11:51+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit
falalo's `pulumi preview` job runs in a `container:` job. Its `run:` step used `if [[ -z "$image" ]]; then` to fall back to a placeholder. The log showed `[[: not found`, the step still passed, and Pulumi then failed because the image was empty. GitHub runs container-job steps with `sh -e`, and `sh` is dash in the holdings-operations-ci image. Inside an `if`, the failed `[[` just reads as false, so the guard is skipped silently. The deploy workflow had the same guard.

## What we decided
Set `defaults: run: shell: bash` at the top of any workflow whose container jobs use bash syntax.

## Why
Host jobs default to bash, so the same step works until the job moves into a container. `sh -e` does not catch it because a failing `if` condition is exempt from `-e`. An explicit `shell: bash` also turns on `pipefail`.

## The cost
Every container image these workflows use must ship bash, and `pipefail` can fail pipelines that used to pass, such as `cmd | head -n1`.
