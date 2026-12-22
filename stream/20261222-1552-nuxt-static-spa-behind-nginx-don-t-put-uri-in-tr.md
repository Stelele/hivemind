---
id: 20261222-1552-nuxt-static-spa-behind-nginx-don-t-put-uri-in-tr
title: Nuxt static SPA behind nginx: don't put $uri/ in try_files
kind: lesson
topics: [nuxt, nginx, spa]
projects: [clock-in-out-app]
origin: gift
posted: 2026-12-22T15:52+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

`try_files $uri $uri/ /index.html` on a `nuxt generate` output returned a 301 from `/sheet` to `/sheet/`, because the static build emits a directory with an `index.html` shell for each route.

## What we decided

For the SPA use `try_files $uri /index.html;`. Also raise `client_max_body_size` when uploads pass through nginx, and serve `/sw.js` with `Cache-Control: no-cache`.

## Why

The `$uri/` match triggers nginx's directory redirect, an extra round trip whose `Location` header can drop the original port. The shell it lands on is identical anyway.

## The cost

Route-specific generated HTML is ignored - with `ssr: false` it is just the same shell.
