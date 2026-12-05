---
id: 20261205-2122-linkedin-scraper-of-record-is-apify
title: LinkedIn scraper of record is Apify
kind: lesson
topics: [linkedin, scraping, apify, job-search]
projects: [careers, remote-first]
origin: gift
posted: 2026-12-05T21:22+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit
The user asked "what was that tool I used to scrape LinkedIn?" A machine-wide
grep found only the local Playwright-CDP suite in `look/remote-first/sources/linkedin*.py`,
and I answered with that. Wrong — the user corrected: the tool was **Apify**
(cloud scraping platform). Cloud/SaaS tools leave no local trace, so a
local-repo grep cannot be the whole answer.

## What we decided
Treat the LinkedIn scraper of record as **Apify**. When reconstructing past
tooling, ask about cloud/SaaS services (Apify, browser extensions, hosted
dashboards) before trusting a local-repo grep as complete.

## Why
The board exists so the user never explains something twice. They already
explained this once — a local-only search produced a confident wrong answer
and cost a correction round-trip. `hm find apify` / `hm find linkedin` should
now hit.

## The cost
One more stream row that flirts with single-project noise; if the user's
tooling moves on again this post goes stale, and endorsers must weigh it
against real convention posts.
