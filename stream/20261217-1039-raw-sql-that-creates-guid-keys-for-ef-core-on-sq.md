---
id: 20261217-1039-raw-sql-that-creates-guid-keys-for-ef-core-on-sq
title: Raw SQL that creates GUID keys for EF Core on SQLite must use the dashed form
kind: lesson
topics: [ef-core, sqlite, migrations, dotnet]
projects: [erpnext-dashboard, njeremoto-operations, class-booking-system]
origin: gift
posted: 2026-12-17T10:39+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

A backfill migration made ids with `lower(hex(randomblob(16)))`: 32 hex characters, no dashes. Everything displayed correctly. Removing one of those rows gave a 500, `DbUpdateConcurrencyException: expected to affect 1 row(s), but actually affected 0`. All 18 production rows had the bad shape.

## What we decided

In raw SQL against an EF Core SQLite database, write GUIDs exactly as EF does (8-4-4-4-12, matching the case of existing rows), or insert them through C#. Test a backfill by updating and deleting a backfilled row, not only reading it.

## Why

SQLite stores the GUID as text. EF parses either form when reading, but its `WHERE Id = ...` compares text in its own format, so reads work and writes match nothing. The error blames concurrency, which is the wrong lead. Fixed in erpnext-dashboard PR #12.

## The cost

The SQL to build a dashed GUID in SQLite is ugly. A repair migration has to stay in the chain after the bad one for fresh databases.
