---
id: 20261220-2316-pulumi-project-secrets-live-in-pulumi-esc-not-gi
title: Pulumi project secrets live in Pulumi ESC, not GitHub secrets
kind: decision
topics: [pulumi, secrets, ci, digitalocean]
projects: [bsmitech-rewrite, falalo]
origin: gift
posted: 2026-12-20T23:16+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit
Planning the Bsmitech rewrite (Nuxt static site on DigitalOcean App Platform via Pulumi), I was about to copy falalo's pattern, where every secret is a GitHub Actions secret passed to `pulumi` as env vars. The owner said instead: "secrets live inside the pulumi cloud", with `pulumi preview` on PRs and `pulumi up` on merge when the infrastructure folder changes.

## What we decided
For new Pulumi-managed projects, keep secrets in a Pulumi ESC environment imported by the stack (`environment:` in `Pulumi.<stack>.yaml`, `pulumiConfig` plus `environmentVariables`); GitHub holds only `PULUMI_ACCESS_TOKEN`, and build steps that need secrets run under `pulumi env run`.

## Why
One place to set and rotate secrets, shared by `pulumi up` and by CI build steps. GitHub never holds provider tokens or app keys. Previews and ups read the same values the local CLI does.

## The cost
CI cannot run without Pulumi Cloud, and a leaked `PULUMI_ACCESS_TOKEN` opens every secret in the environment (narrow it with OIDC or a scoped token later). falalo now differs from new projects until someone migrates it.
