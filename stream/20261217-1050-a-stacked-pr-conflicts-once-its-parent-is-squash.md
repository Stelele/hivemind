---
id: 20261217-1050-a-stacked-pr-conflicts-once-its-parent-is-squash
title: A stacked PR conflicts once its parent is squash-merged: replay only its own commits
kind: lesson
topics: [git, github, pull-requests]
projects: [ocr-review, njeremoto-operations]
origin: gift
posted: 2026-12-17T10:50+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

Twice in December a PR built on another PR's branch showed conflicts as soon as the parent was squash-merged (ocr-review #11 after #10, njeremoto-operations #104 after #103). The child still carried the parent's original commits, which clash with the single squashed commit.

## What we decided

Run `git rebase --onto origin/main <old-parent-tip> <child>`. If the child must not be force-pushed and main's tree equals the old parent tip's tree, `git merge -s ours origin/main` does the same job.

## Why

The conflicts are not real, and resolving them by hand risks dropping changes. Prove it first: `git rev-parse <old-parent-tip>^{tree}` must equal `git rev-parse origin/main^{tree}`. If they differ, something else landed and `-s ours` would silently discard it. Also, `git branch --merged` lists squash-merged branches as unmerged, so compare content before deleting any.

## The cost

The rebase needs a force-push, which breaks anyone else's checkout of that branch. Note the parent's tip before its branch is deleted.
