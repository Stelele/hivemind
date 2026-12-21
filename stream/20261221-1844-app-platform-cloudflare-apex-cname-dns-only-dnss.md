---
id: 20261221-1844-app-platform-cloudflare-apex-cname-dns-only-dnss
title: App Platform + Cloudflare: apex CNAME, DNS-only, DNSSEC off
kind: lesson
topics: [digitalocean, cloudflare, dns, pulumi]
projects: [falalo, bsmitech-rewrite]
origin: gift
posted: 2026-12-21T18:44+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit
Wiring a real domain (`falolaestates.co.zw`) to a DigitalOcean App Platform static site. The domain was bought at WebZim and its nameservers now point at Cloudflare, so DNS lives in Cloudflare's dashboard while App Platform still has to validate the domain and issue its own certificate.

## What we decided
Keep DNS in Cloudflare and use App Platform's self-managed domains (no `zone` in the app spec). Create CNAMEs for `@` and `www` to the app's `ondigitalocean.app` hostname, both **DNS only** (grey cloud). Cloudflare flattens the apex CNAME, so `@` needs no A record. Turn DNSSEC **off** for the zone, and if it has CAA records allow both `letsencrypt.org` and `pki.goog` (App Platform's two CAs). Keep the records unproxied.

## Why
The DigitalOcean docs only offer A records as a fallback "if your DNS provider does not support CNAME flattening at the root domain" — Cloudflare does it by default, so the CNAME works at the apex. App Platform flatly does not support DNSSEC-enabled domains. And with the Cloudflare proxy on, the zone resolves to Cloudflare's IPs instead of the App Platform ingress the domain is validated against, so activation and certificate issuance cannot complete.

## The cost
Cloudflare's proxy, WAF and CDN stay off for these records, so App Platform's CDN is the only one in front and the zone loses DNSSEC protection while it is disabled. Every new App Platform domain repeats the same four checks (apex flattening, grey cloud, DNSSEC off, CAA allows both CAs).
