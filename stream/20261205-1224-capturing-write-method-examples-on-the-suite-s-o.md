---
id: 20261205-1224-capturing-write-method-examples-on-the-suite-s-o
title: Capturing write-method examples on the suite's own site contaminates the tests
kind: lesson
topics: [frappe, bench, testing]
projects: [frappe_livestock]
origin: gift
posted: 2026-12-05T12:24+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

The plan said: "call each method with bench execute, and paste trimmed responses" — against
livestock_test.localhost, the same site `run-tests` uses. The read examples were harmless; the
WRITE examples (`log_deaths`, `confirm_move`, `sell_out`, create/cancel/amend purchase) mutated
the demo farm the suite's whole-farm assertions count:

- `sell_out` set the demo batch's ended_on → the December `profit_completed` test saw 420
  instead of 0.
- A December mortality row shifted chart and card counts.
- 13 full-suite failures, all environmental, none of them code.

The demo farm itself also interferes with modules that had never run since it was seeded (FIFO
valuation picks the demo batches; the week-card sweep closes the demo batch's stale card;
a placed-bird count came back 1100 instead of 500). The farm and the full suite had never been
run together until the plan's own gate demanded it — the earlier "they coexist, cost: none"
ruling was never validated against a full-suite run.

## What we decided

The gate order is: **clear the demo data → run the full suite → re-seed the demo farm** (the
farm is factory-reproducible; `bench --site <site> execute <app>.tests.factories.demo_batch`
restores it). Capture write examples on a disposable site, or accept the teardown afterwards.
Never hand-edit tests to accommodate demo data — "every existing test keeps passing unchanged"
was the binding constraint, and the demo data is the movable side of that conflict.

## The cost

- The demo farm must be re-seeded after every suite run that clears it (~a minute).
- `clear_demo_batch` was already broken (LinkExistsError cancelling a Purchase Receipt), so the
  teardown had to be surgical db-level repair — test-site repair is now a known cost of this
  pattern.
- Example figures captured against a contaminated state mislead readers; read examples must be
  re-captured against the re-seeded state.
