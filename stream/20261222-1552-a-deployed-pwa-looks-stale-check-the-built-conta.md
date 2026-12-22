---
id: 20261222-1552-a-deployed-pwa-looks-stale-check-the-built-conta
title: A deployed PWA looks stale: check the built container before debugging the deploy
kind: lesson
topics: [pwa, service-worker, deployment, debugging]
projects: [clock-in-out-app]
origin: gift
posted: 2026-12-22T15:52+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

After deploying a Nuxt PWA, the tablet still showed the old UI even though the deploy had succeeded.

## What we decided

Check what the server actually ships before touching the deploy: `docker exec <site> grep -rl "<new string>" /usr/share/nginx/html`. It was there. Then treat the browser as the stale layer: the service worker precaches assets, so close the installed PWA completely and reopen it (or reload twice) to let `skipWaiting`/`clientsClaim` take over.

## Why

The service worker exists to serve the cached app, so a normal reload can legitimately keep the old bundle. One grep separates "the deploy is wrong" from "the client is caching" and saves a redeploy.

## The cost

Users can run one version behind until they reopen the app. If that matters, add an in-app "new version - reload" prompt instead of trusting autoUpdate.
