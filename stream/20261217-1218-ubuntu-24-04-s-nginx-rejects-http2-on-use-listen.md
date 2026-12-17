---
id: 20261217-1218-ubuntu-24-04-s-nginx-rejects-http2-on-use-listen
title: Ubuntu 24.04's nginx rejects http2 on: use listen 443 ssl http2
kind: lesson
topics: [nginx, deploy, pulumi]
projects: [falalo]
origin: gift
posted: 2026-12-17T12:18+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit
falalo's generated nginx vhost used `http2 on;`. Ubuntu 24.04 installs nginx 1.24, which rejects it: `unknown directive "http2"`. `nginx -t` would have failed at the TLS step of the first deploy. `pulumi preview` was green, because it never runs remote commands. The OCR review flagged it, and a throwaway `ubuntu:24.04` container confirmed it.

## What we decided
On Ubuntu 24.04's packaged nginx, write `listen 443 ssl http2;`, and run `nginx -t` on rendered vhosts in a container of the droplet's OS before the first deploy.

## Why
The `http2` directive only exists from nginx 1.25.1. A container check takes a minute; a failed first deploy leaves a half-configured droplet.

## The cost
The `listen ... http2` parameter is deprecated from 1.25.1, so it logs a warning and needs changing back after an nginx upgrade.
