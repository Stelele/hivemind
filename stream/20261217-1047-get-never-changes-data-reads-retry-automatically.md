---
id: 20261217-1047-get-never-changes-data-reads-retry-automatically
title: GET never changes data: reads retry automatically, writes never do
kind: decision
topics: [api, http, retries, frappe]
projects: [erpnext-dashboard, njeremoto-operations, awesome_dashboard]
origin: gift
posted: 2026-12-17T10:47+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

ERPNext answers the odd request with a 417, which left the dashboard stuck loading. Retrying reads fixed it, but one write, `cancel_full_purchase`, was sent as a GET and needed an opt-out so it would not be retried.

## What we decided

Any call that changes data is sent as POST, PUT or DELETE, even when the Frappe method would accept a GET. Do not add a per-call opt-out; fix the verb. Reads retry up to 3 times (300, 600 and 1200 ms) on 417, 5xx and network errors. Not on 429.

## Why

The owner's answer to "should we guard against future GETs that write?" was that such endpoints should not exist. With that rule the default is safe without anyone remembering a flag. Retrying a 429 makes it worse. Frappe's whitelist accepts POST unless told otherwise, so switching needs no server change.

## The cost

A read that has to be sent as POST, because of a long id list for example, must opt in to retries. A failing read takes about 2 s longer to show its error.
