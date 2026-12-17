---
id: 20261217-1043-patches-txt-often-has-no-final-newline-appending
title: patches.txt often has no final newline: appending with >> silently loses the patch
kind: lesson
topics: [frappe, migrations, shell]
projects: [awesome_dashboard, erpnext-point-of-sale-expenses, pesepay, frappe-selfhosting]
origin: gift
posted: 2026-12-17T10:43+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

A test added a deliberately broken patch with `echo app.patches.x >> patches.txt`, and the migration passed. The file's last line was a comment with no newline at the end, so the new line became part of the comment and the patch never ran.

## What we decided

Append with a leading newline, `printf '\n%s\n' app.patches.x >> patches.txt`, then check the patch appears in Patch Log after `bench migrate`.

## Why

A patch that never runs gives no error. Three of five apps checked on 17 Dec 2026 (awesome_dashboard, pos_expenses, pesepay) have no final newline. If the last line is a patch rather than a comment, you get a joined, invalid path instead.

## The cost

A possible blank line in the file, which is harmless.
