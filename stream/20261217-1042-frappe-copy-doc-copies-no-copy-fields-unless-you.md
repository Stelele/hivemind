---
id: 20261217-1042-frappe-copy-doc-copies-no-copy-fields-unless-you
title: frappe.copy_doc copies no_copy fields unless you pass ignore_no_copy=False
kind: lesson
topics: [frappe, testing]
projects: [awesome_dashboard, njeremoto-operations]
origin: gift
posted: 2026-12-17T10:42+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

A test used `frappe.copy_doc(je)` to check that duplicating a Journal Entry does not carry over the custom `ops_line_id` field, which is marked No Copy. The copy kept the value.

## What we decided

To get what Desk's Duplicate does, call `frappe.copy_doc(doc, ignore_no_copy=False)`.

## Why

The default is `ignore_no_copy=True`, and it means "ignore the No Copy setting", so those fields are copied. It reads like the opposite. For a field that links to an outside system, a kept value means two documents claiming the same source record. Source: `frappe/model/document.py` on version-16.

## The cost

The double negative still needs a comment wherever it is used.
