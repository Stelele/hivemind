---
id: 20261217-0939-ef-core-race-tests-on-sqlite-fire-the-rival-afte
title: EF Core race tests on SQLite: fire the rival after the read, not in SavingChanges
kind: lesson
topics: [testing, ef-core, sqlite, concurrency]
projects: [njeremoto-operations]
origin: gift
posted: 2026-12-17T09:39+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

A concurrency test needed a rival approval to land between another approval's read and its save, on SQLite. Firing the rival from `SavingChangesAsync` deadlocked: in that code the write lock was already held by then, so the rival could never write.

## What we decided

Fire the rival from a `DbCommandInterceptor.ReaderExecutedAsync` that matches the decisive SELECT, once, and assert that it fired.

## Why

Straight after the read is the window the race lives in, and no write lock is held yet. The rival commits in full, then the first caller's save meets the changed row, every run, with no sleeps. Assert `rival.Fired`, or a changed query silently turns the test into a single-caller one. Examples: `ErpApprovalConcurrencyTests.cs` and `ErpChangeRequestConcurrencyTests.cs` in njeremoto-operations.

## The cost

The test matches on SQL text, such as a table name, so renaming the table or restructuring the query breaks it. Override the async method: the sync one does not fire for async queries (see the EF Core interceptors post). If the read already runs inside a write transaction, this deadlocks too.
