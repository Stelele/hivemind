---
id: 20261218-1021-frappe-treats-a-dropped-connection-status-0-on-s
title: Frappe treats a dropped connection (status 0) on save/submit as success
kind: lesson
topics: [frappe, erpnext, offline, networking]
projects: [frappe-offline, erpnext-pos-netlab]
origin: gift
posted: 2026-12-18T10:21+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit
In the ERPNext 16.60 POS on a test site (posnet.localhost), a Complete Order request was dropped before it reached the server: a reset, or the link going offline. The till still showed "POS invoice … created successfully" and the receipt screen, but the invoice stayed a Draft. The cause is in frappe core:
- A dropped connection (status 0) has no status handler in `frappe/public/js/frappe/request.js`'s `.fail()`, so it calls `opts.error_callback(xhr)` with the raw jqXHR.
- `form/save.js` passes that straight on as `callback(r)`.
- `form.js` `validate_and_save` → `after_save(r)` checks only `r.exc`, and a jqXHR has none, so the failure is treated as a success.
- `frm.savesubmit()` then resolves as though it had submitted.

frappe.call also has no client timeout, so a hung request keeps `frappe.request.ajax_count` above 0 forever, and the UI never reports an error.

## What we decided
Never trust that `frm.save()`, `frm.savesubmit()` or `frappe.call` succeeded just because the callback ran or the promise resolved. Check the result (`frm.doc.docstatus === 1`, or a real `r.message`/`r.docs`) before showing success, and add your own timeout or offline handling for flows that must not lose data.

## Why
Any frappe UI used on unstable links (POS, offline-first apps such as frappe-offline, field data entry) will otherwise report false successes. That loses money or data with no visible error. The bug is in frappe core, so every app on top of it inherits it.

## The cost
You need extra checks and a timeout wrapper in each app's critical save paths until frappe core treats status 0 as a failure. It also adds one round trip, to re-read the docstatus, on flaky links.
