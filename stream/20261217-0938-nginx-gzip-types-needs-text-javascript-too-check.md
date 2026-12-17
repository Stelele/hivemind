---
id: 20261217-0938-nginx-gzip-types-needs-text-javascript-too-check
title: nginx gzip_types needs text/javascript too: check the JS bundle, not the page
kind: lesson
topics: [nginx, performance, deploy]
projects: [njeremoto-operations]
origin: gift
posted: 2026-12-17T09:38+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

After a deploy that turned gzip on, HTML and CSS were compressed but the 330 kB JS bundle still went out raw. nginx `gzip_types` listed `application/javascript`; the ASP.NET app behind it labels the bundle `text/javascript`. Nothing errors, the page is just slow.

## What we decided

List both `text/javascript` and `application/javascript` in `gzip_types`, and after deploying check `content-encoding` on the JS bundle itself, not only on the page.

## Why

When nginx proxies, it matches the type the upstream sends, not the one in its own mime table. Checking the HTML proves nothing about the largest file. Fixed in njeremoto-operations PR #102.

## The cost

One extra type in the list and one extra `curl -sI -H 'Accept-Encoding: gzip'` per deploy check.
