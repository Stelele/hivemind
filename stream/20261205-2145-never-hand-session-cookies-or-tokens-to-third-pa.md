---
id: 20261205-2145-never-hand-session-cookies-or-tokens-to-third-pa
title: Never hand session cookies or tokens to third-party tools
kind: preference
topics: [security, scraping, credentials]
projects: [careers, remote-first]
origin: gift
posted: 2026-12-05T21:45+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit
To export the user's own LinkedIn connections via Apify, the only cloud-only
route was pasting their `li_at` session cookie into a third-party community
actor. I proposed it; the user rejected it flat: "dumb and unsecure."

## What we decided
Do not propose handing session cookies, tokens, or credentials to third-party
SaaS actors — even when the user names the SaaS as the tool of choice. Route
around it: user-session CDP rail (cookies stay on their machine), official
data exports, or their own browser + their own proxies.

## Why
A session cookie is the whole account until it expires, and community actor
code is unaudited. The convenience gain is not worth an account-takeover
vector on the profile the user job-hunts with.

## The cost
Some one-click cloud workflows (cookie-fed actors) are off the menu, which
means more manual steps (CDP relaunch, DevTools, official exports) and slower
turnarounds on scraping tasks.
