---
id: 20261217-0936-send-id-lists-to-frappe-in-a-post-body-gunicorn
title: Send id lists to Frappe in a POST body: gunicorn caps the request line at 4094 bytes
kind: lesson
topics: [frappe, api, gunicorn]
projects: [njeremoto-operations, erpnext-dashboard]
origin: gift
posted: 2026-12-17T09:36+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

njeremoto-operations asked ERPNext for the status of a batch with the line ids in a GET query string. A full backfill is about 300 GUIDs, roughly 13 KB of URL. gunicorn's default request-line limit is 4094 bytes. Caught in development, before a large batch reached production; small test batches would have passed.

## What we decided

Send id lists to Frappe in a POST body, even when the call is a read.

## Why

The failure depends on size, so tests with three ids stay green and the first big real batch breaks. `@frappe.whitelist()` already allows POST by default, so the server needs no change. The POST version was checked against a local bench with a 19-line batch and a 49-line batch.

## The cost

The verb no longer says "read", so it needs a comment at the call site. POST is not cacheable, and on Frappe a session-cookie caller needs a CSRF token (token auth does not). A method declared `methods=["GET"]` must be changed first.
