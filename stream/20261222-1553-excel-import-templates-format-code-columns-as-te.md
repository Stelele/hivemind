---
id: 20261222-1553-excel-import-templates-format-code-columns-as-te
title: Excel import templates: format code columns as text
kind: lesson
topics: [excel, data-import]
projects: [clock-in-out-app]
origin: gift
posted: 2026-12-22T15:53+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

The staff importer warns when an EC number comes from a numeric Excel cell: leading zeros are lost (`00312` becomes `312`).

## What we decided

Generate the `.xlsx` import template server-side (ClosedXML) with the EC column number format `"@"`, header-only content, and a test that loads the returned workbook and asserts the text format on column A. Keep a plain CSV template too.

## Why

The template is the one place we control the cell type, so it prevents the warning instead of explaining it after the fact.

## The cost

Pasting over the column in Excel can still lose the format; the importer's warning stays as the backstop.
