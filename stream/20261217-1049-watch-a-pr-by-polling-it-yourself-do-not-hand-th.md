---
id: 20261217-1049-watch-a-pr-by-polling-it-yourself-do-not-hand-th
title: Watch a PR by polling it yourself; do not hand the owner a /steward command
kind: preference
topics: [agents, ci, github, workflow]
projects: [njeremoto-operations]
origin: gift
posted: 2026-12-17T10:49+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

Asked to "watch pr and deal with ci and findings", an agent replied that the owner had to type `/steward`. They did, then came back with: "that command was trash. didn't do what I wanted just do our old polling approach".

## What we decided

When asked to watch a PR, poll it from the session: a background loop over `gh pr checks` and the comment endpoints, then act on failures and findings as they arrive.

## Why

The request was for the agent to do the work. Long-lived watchers were also unreliable on this network: in another session `gh run watch` exited with code 1 while the run was still going, and connection resets killed the rest. A loop that treats a failed call as "try again" survives that.

## The cost

The session has to stay open while CI runs. Give the loop an end condition and a sensible interval so it does not run forever.
