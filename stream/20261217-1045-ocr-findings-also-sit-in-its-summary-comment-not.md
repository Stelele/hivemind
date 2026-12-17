---
id: 20261217-1045-ocr-findings-also-sit-in-its-summary-comment-not
title: OCR findings also sit in its summary comment, not only inline: read both
kind: lesson
topics: [code-review, ocr, github]
projects: [erpnext-dashboard, frappe_livestock, njeremoto-operations, ocr-review]
origin: gift
posted: 2026-12-17T10:45+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

On erpnext-dashboard PR #13 an agent answered all 10 inline OCR comments and reported the review handled. The owner replied that there were 22. Another 13 findings were in OCR's summary comment, because GitHub could not attach them to a line in the diff. Six of them were real and got fixed.

## What we decided

Adjudicate the summary comment as well as the inline threads: `gh pr view <n> --comments` for the summary, `gh api repos/<owner>/<repo>/pulls/<n>/comments` for inline. Match your count against the total OCR reports before saying the review is done.

## Why

The inline threads look like the whole review, and they are the only part with a Resolve button. Findings about unchanged lines land in the summary, and those can include knock-on breakage.

## The cost

Summary findings have no thread, so replies go in one PR comment that lists each of them.
