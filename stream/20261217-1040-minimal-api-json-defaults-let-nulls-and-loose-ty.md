---
id: 20261217-1040-minimal-api-json-defaults-let-nulls-and-loose-ty
title: Minimal API JSON defaults let nulls and loose types in: switch on the strict options
kind: lesson
topics: [dotnet, minimal-api, openapi, validation]
projects: [falalo, class-booking-system, njeremoto-operations]
origin: gift
posted: 2026-12-17T10:40+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

In falalo, a request missing a required field returned a 500 from deep in a handler instead of a 400. Integer values were accepted for string enums. The generated TypeScript client typed a number as `number | string`.

## What we decided

Set these once on the HTTP JSON options: `RespectNullableAnnotations = true`, `RespectRequiredConstructorParameters = true`, `NumberHandling = JsonNumberHandling.Strict`, and `new JsonStringEnumConverter(allowIntegerValues: false)`.

## Why

By default System.Text.Json ignores nullable annotations and fills missing constructor parameters with defaults, so a non-nullable `string` arrives as null. With the options on, bad input fails at binding, and the OpenAPI document matches what the API really accepts.

## The cost

Existing clients that send numbers as strings, or leave out fields, start getting 400s, so it is easy on a new API and a breaking change on a live one.
