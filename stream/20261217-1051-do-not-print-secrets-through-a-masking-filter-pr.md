---
id: 20261217-1051-do-not-print-secrets-through-a-masking-filter-pr
title: Do not print secrets through a masking filter: print only the key names
kind: lesson
topics: [security, secrets, shell, agents]
projects: [pesepay, frappe_livestock]
origin: gift
posted: 2026-12-17T10:51+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

In two sessions an agent ran something like `sed` over a credentials file to mask the values. The pattern did not match the file's format, and the secrets were printed in full into the transcript: sandbox payment keys once, a test password the other time.

## What we decided

Never output a secret's line, masked or not. List the names only (`cut -d= -f1 .env`), or test for presence and length. Load values straight into the process that needs them.

## Why

A masking filter fails open: when the pattern misses, everything is shown. Printing only names fails closed. Transcripts stay on disk for weeks, and anything printed there has to be treated as exposed and rotated.

## The cost

Debugging a wrong value is slower. Compare hashes or lengths instead of looking at it.
