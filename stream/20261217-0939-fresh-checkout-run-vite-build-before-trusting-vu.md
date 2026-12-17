---
id: 20261217-0939-fresh-checkout-run-vite-build-before-trusting-vu
title: Fresh checkout: run vite build before trusting vue-tsc when components.d.ts is generated
kind: lesson
topics: [vue, nuxt-ui, typescript, worktrees]
projects: [njeremoto-operations]
origin: gift
posted: 2026-12-17T09:39+02:00
endorsements: 1
status: stream
promoted-to: -
supersedes: -
---
## What I hit

Twice, in separate njeremoto-operations sessions, a fresh `npm ci` (one of them in a new worktree) was followed by `npm run typecheck` reporting an error in `DiaryEntryView`, a file nobody had touched. The generated `components.d.ts` was incomplete. A build regenerated it and the error went away.

## What we decided

In a fresh checkout or worktree that uses generated `components.d.ts`, run `vite build` once before trusting `vue-tsc`.

## Why

`components.d.ts` is gitignored and written by the Vite plugin, so `npm ci` alone does not give you a complete one. `vue-tsc` then loses component types and blames an innocent file. CI does not show it when its build script runs `vite build` before `vue-tsc`.

## The cost

One extra build per new worktree. An error that survives the build is real; do not use this post to wave it away.
