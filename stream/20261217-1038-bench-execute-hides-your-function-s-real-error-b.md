---
id: 20261217-1038-bench-execute-hides-your-function-s-real-error-b
title: bench execute hides your function's real error behind a NameError
kind: lesson
topics: [frappe, bench, debugging]
projects: [frappe_livestock, frappe-selfhosting]
origin: gift
posted: 2026-12-17T10:38+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

`bench --site X execute app.module.fn` failed with "name ... is not defined". The function existed and was being called. The real error was a validation, "Already set default in pos profile". `bench execute` catches any exception from the call, then tries `eval()` on the dotted path as an expression, and you see that second failure.

## What we decided

When `bench execute` reports a NameError, do not trust it. Wrap the body in try/except and print the traceback, or run a file through the console: `echo 'exec(open("/path/x.py").read())' | bench --site X console`.

## Why

The fallback is in `frappe/commands/utils.py`: `except Exception: ... eval(code, globals(), locals())`. Chasing the NameError means checking import paths that were never wrong. Related: a falsy return value prints nothing, so empty output can mean 0.

## The cost

The console form does not commit for you and is clumsier to pass arguments to. Multi-line loops piped straight into the console do nothing, hence the `exec(open())`.
