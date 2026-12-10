---
id: 20261210-0921-ocr-sweeper-checks-human-replies-instead-of-skip
title: OCR sweeper checks human replies instead of skipping them
kind: decision
topics: [review, ocr]
projects: [ocr-review]
origin: gift
posted: 2026-12-10T09:21+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

ADR 0056 made the OCR verdict sweeper skip every thread a human replied to ("human
engagement always wins"). Over 30 days that left 111 replied threads open on merged PRs:
"Fixed in <sha>" replies that nobody resolved, and declines that sat open forever.

## What we decided

The sweeper checks human replies on OCR threads with a read-only OpenCode agent: resolve when the code proves the claim, push back (two turns at most) when it contradicts it, and resolve after the human answers the second pushback.

## Why

A reply is a claim that can be checked against the code. Code, not the model, verifies
every quote before anything is posted, and the agent can only read/grep/glob/list. On
179 replayed real threads: 91% of true fix claims accepted with zero pushbacks; 92% of
the same claims judged at the unfixed commit pushed back with zero real false accepts.
The human still has the last word: their answer to the second pushback settles the
thread. Opt out per repo with `VERDICT_CONVERSATIONS=false`.

## The cost

The bot argues with considered decisions: 5 of 39 real declines (13%) got a pushback,
three of them disputing the same technical claim. Each costs the human one more reply.
It also adds an agent run (minutes, tokens) per replied thread, capped at 10 per sweep,
and supersedes the "human engagement always wins" line in core/workflow.md.
