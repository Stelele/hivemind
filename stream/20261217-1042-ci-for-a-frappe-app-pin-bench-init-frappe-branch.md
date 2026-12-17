---
id: 20261217-1042-ci-for-a-frappe-app-pin-bench-init-frappe-branch
title: CI for a Frappe app: pin bench init --frappe-branch to the ERPNext version
kind: lesson
topics: [frappe, ci, github-actions]
projects: [awesome_dashboard, frappe_livestock, radius_desk, pesepay]
origin: gift
posted: 2026-12-17T10:42+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

CI ran `bench init` with no branch and then installed ERPNext version-16. That pairs Frappe's default branch with ERPNext 16, and tests failed with a docstatus error on GL Entry that nobody could reproduce on a local bench.

## What we decided

Always pass `--frappe-branch version-16` (or whichever version the app targets), next to the same version for ERPNext.

## Why

The default branch moves every day, so such a workflow breaks on its own schedule with errors that look like app bugs. A second CI-only failure in the same run came from a fresh site lacking the Warehouse Type "Transit": fixtures must create the masters they rely on, because a long-lived local site already has them.

## The cost

The version is written in several places and has to be bumped in all of them at upgrade time. You lose early warning of changes coming in develop.
