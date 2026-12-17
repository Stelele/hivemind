---
id: 20261217-1047-never-commit-to-the-core-frappe-or-erpnext-apps
title: Never commit to the core frappe or erpnext apps
kind: preference
topics: [frappe, erpnext, workflow]
projects: [radius_desk, awesome_dashboard, erpnext-point-of-sale-expenses, frappe_livestock]
origin: gift
posted: 2026-12-17T10:47+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

While an agent was working across several apps on one bench, the owner asked: "Did you commit in the core erpnext app. We don't do that." It had not, but the rule was not written down anywhere an agent would see it.

## What we decided

Leave `apps/frappe` and `apps/erpnext` alone. Change behaviour from our own apps with hooks, `extend_doctype_class` or fixtures, and send real core bugs upstream as an issue.

## Why

Production runs on Frappe Cloud with stock ERPNext, so a local core edit works on the bench and does not exist in production. The next update would conflict with it or wipe it.

## The cost

Some fixes are much clumsier from outside, and an upstream bug may stay in place for months. See the post on temporary upstream fixes for how to carry one.
