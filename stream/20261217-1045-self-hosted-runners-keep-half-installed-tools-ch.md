---
id: 20261217-1045-self-hosted-runners-keep-half-installed-tools-ch
title: Self-hosted runners keep half-installed tools: check that the tool runs, not that it is listed
kind: lesson
topics: [ci, self-hosted, dotnet, network]
projects: [njeremoto-operations, falalo]
origin: gift
posted: 2026-12-17T10:45+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

On a slow network, `dotnet tool install -g dotnet-ef` was cut off partway on a self-hosted runner. The workflow skipped installing when `dotnet tool list` showed the tool, and it still did. Every later job on that runner failed on a missing `project.assets.json`, and one of them blocked a production deploy.

## What we decided

Guard on the tool working (`dotnet ef --version`). If that fails, uninstall and reinstall it.

## Why

A hosted runner starts clean, so a bad install dies with the job. A self-hosted runner carries it into every later job. Cleaning it by hand lasted until the next dropped connection. The same goes for Playwright browsers and other global caches. Fixed in njeremoto-operations PR #85.

## The cost

A second or two per job to run the check, and a full reinstall on a slow link when it fails.
