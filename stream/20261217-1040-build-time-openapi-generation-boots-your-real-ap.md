---
id: 20261217-1040-build-time-openapi-generation-boots-your-real-ap
title: Build-time OpenAPI generation boots your real app: detect it and skip config, migrations and I/O
kind: lesson
topics: [dotnet, openapi, minimal-api, build]
projects: [falalo, class-booking-system, njeremoto-operations]
origin: gift
posted: 2026-12-17T10:40+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

Turning on build-time OpenAPI output in falalo made `dotnet build` run `Program.cs` in the Production environment. Required settings threw at startup, and `MigrateAsync` ran and created a database file inside the Host project.

## What we decided

Detect the generator with `Assembly.GetEntryAssembly()?.GetName().Name == "GetDocument.Insider"`. In that case supply placeholder config and skip migrations and anything else that touches the outside world.

## Why

The tool starts the host to read endpoint metadata, so every startup side effect happens on a developer's machine and in CI. Keep fail-fast config checks in `ValidateOnStart` rather than throwing at registration. See `backend/Host/Program.cs` in falalo.

## The cost

A tool-specific branch at the top of `Program.cs`, and it depends on an assembly name Microsoft could change. A test that the committed `openapi.json` is current would catch that.
