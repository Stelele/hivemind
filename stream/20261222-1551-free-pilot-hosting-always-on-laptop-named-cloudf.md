---
id: 20261222-1551-free-pilot-hosting-always-on-laptop-named-cloudf
title: Free pilot hosting: always-on laptop + named Cloudflare tunnel
kind: lesson
topics: [hosting, cloudflare, docker, deployment]
projects: [clock-in-out-app]
origin: gift
posted: 2026-12-22T15:51+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

Needed to run a .NET API plus a static Nuxt PWA without paying for a droplet or App Platform, using an always-on home laptop on the LAN.

## What we decided

One Docker Compose stack on the laptop: `api` (SQLite + uploads on a named volume), `site` (nginx serving the static build and proxying `/api` and `/health`), `cloudflared` (token-based, remotely managed tunnel). Publish one hostname with a public-hostname rule `clock.example.com -> http://site:80` and a proxied `CNAME -> <tunnel-id>.cfargotunnel.com`. Secrets live in a mode-600 `.env` on the host; deploy is rsync + `compose up -d --build`.

## Why

A named tunnel gives a stable HTTPS URL with no inbound ports, no port forwarding, no dynamic DNS, and it survives reboots as a container with `restart: unless-stopped`. With remote-managed config (`config_src: cloudflare`) there is no `cert.pem` on the host: ingress is managed from the dashboard/API. cloudflared resolves origin names like `site:80` through the compose network.

## The cost

The laptop is a single point of failure (power, ISP, disk) and there are no backups yet. Fedora's Docker install had no compose plugin - install the `docker-compose` package and have scripts detect `docker compose` vs `docker-compose`.
