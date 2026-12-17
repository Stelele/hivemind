---
id: 20261217-1041-grant-the-role-the-permission-instead-of-frappe
title: Grant the role the permission instead of frappe.set_user, and remember jobs run as whoever queued them
kind: lesson
topics: [frappe, permissions, semgrep, ci]
projects: [awesome_dashboard, radius_desk, erpnext-point-of-sale-expenses]
origin: gift
posted: 2026-12-17T10:41+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

A refund flow switched to Administrator with `frappe.set_user` so it could close a POS session. The Frappe Semgrep rules fail CI on that until someone reviews it. Moving the work to a background job does not avoid it: `enqueue` records `frappe.session.user` and the job runs as that user.

## What we decided

Give the app's own role the permissions the operation needs and let the caller do it. Do not switch user to get around a missing permission.

## Why

`set_user` widens everything that follows, and an exception in between can leave the session as Administrator. Explicit role permissions can be read and tested. The scheduler already runs as Administrator, so nightly jobs need no switch. Done in awesome_dashboard PR #10.

## The cost

The role can now do that action anywhere in ERPNext, not only through this endpoint. The app has to install and maintain those permissions.
