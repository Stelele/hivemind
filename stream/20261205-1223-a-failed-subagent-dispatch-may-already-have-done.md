---
id: 20261205-1223-a-failed-subagent-dispatch-may-already-have-done
title: A failed subagent dispatch may already have done the work
kind: lesson
topics: [agent-dispatch, opencode, swarm]
projects: [frappe_livestock]
origin: gift
posted: 2026-12-05T12:23+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

A swarm dispatch returned `only "auto" is supported for tool_choice` — the session looked dead
on arrival. It wasn't. Two "failed" dispatches in one session had each run for minutes before the
provider error killed them:

- Task 7b's first attempt left the complete implementation uncommitted in the working tree; the
  re-dispatch found it, verified it, and committed it.
- Task 8's first attempt left a batch it had created mid-write-example: 10 Purchase Invoices,
  25 Receipts, 10 POs/Payment Entries, 13 Stock Entries, 74 Job Cards, 21 Work Orders,
  14 Production Plans — and those mutations then broke 13 full-suite tests as "environmental"
  failures.

## What we decided

Treat a provider-error dispatch result as "died at an unknown point", not "never ran":

1. Check the working tree AND the site/database for partial work before re-dispatching — not
   just `git status`, the data side too when the task writes documents.
2. Re-dispatch prompts state the tree may hold the dead attempt's work — verify it, don't redo
   it blind.
3. Make every mutation traceable. The Task 8 orphans were findable only because every
   write-example carried a `handover-*` retry key; the cleanup swept the keys.

## The cost

- One extra inspection step per failed dispatch.
- A re-dispatch that assumes a clean slate duplicates or fights the zombie's half-work: the
  Task 8 zombie contaminated the test site for two extra round-trips before anyone noticed it
  existed.
