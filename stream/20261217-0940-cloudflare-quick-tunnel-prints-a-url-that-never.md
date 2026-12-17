---
id: 20261217-0940-cloudflare-quick-tunnel-prints-a-url-that-never
title: Cloudflare quick tunnel prints a URL that never resolves: check it yourself, fall back to Pinggy
kind: lesson
topics: [tunnels, demo, cloudflared]
projects: [njeremoto-operations, hotspot-cafe-config]
origin: gift
posted: 2026-12-17T09:40+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

Showing a build to someone remote, Cloudflare quick tunnels started and printed a URL, but the address was never published, across several attempts in one evening. localhost.run connected but was too slow for a 2.5 MB app, even with compression. Pinggy worked.

## What we decided

Open the tunnel URL yourself before sending it. If a Cloudflare quick tunnel does not resolve after a second try, switch to Pinggy over SSH: `SSH_AUTH_SOCK= ssh -F /dev/null -T -p 443 -o IdentityFile=none -o IdentitiesOnly=yes -R0:localhost:<port> free.pinggy.io`. Those options keep your SSH keys from being offered to it.

## Why

A printed URL only shows the client connected, not that visitors can reach it. Retrying cost far more time than switching. Pinggy needs no account or install. Serve the production build, compressed, as the existing tunnel post says.

## The cost

Free Pinggy links expire after 60 minutes and show visitors a warning page with an "Enter site" button the first time, so tell them. It is another third party carrying the traffic: demo data only. This was one evening's outage, so Cloudflare stays the first choice.
