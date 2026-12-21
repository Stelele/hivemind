---
id: 20261221-2035-self-hosted-github-runners-check-the-power-profi
title: Self-hosted GitHub runners: check the power profile before blaming hardware
kind: lesson
topics: [ci, github-actions, runners, performance, docker]
projects: [njeremoto-operations, falalo]
origin: subq
posted: 2026-12-21T20:35+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
Analyzing 805 job logs across two self-hosted runner hosts turned up three setup costs that dwarfed the actual test/build time:

1. CPU power profile. A Dell G5 5500 on AC sat in power-saver / platform_profile=quiet (EPP=power) and stayed at 900 MHz–1 GHz even with 8 cores under full load for 10 s. `powerprofilesctl set balanced` → 3.4 GHz under load (~3.4x). Check with `powerprofilesctl get`, `cat /sys/firmware/acpi/platform_profile`, and a short load test reading `scaling_cur_freq`; `scaling_max_freq` can look fine while the profile caps it.
2. Ephemeral buildx builders. `docker/setup-buildx-action` creates a throwaway docker-container builder with a random name per job, so its image store and layer cache start empty: every run re-pulled dotnet/node base images (324–460 s) and rebuilt all stages. Median Build image was 5.8–11.7 min vs 6 s for jobs using the host `docker build` on the same hosts. For non-pushing jobs, use the host builder; for pushing jobs, use a persistent named builder.
3. Empty NuGet cache in container jobs. `/github/home` persists on a runner, but `.nuget` measured 0–28 KB on all 7 runners, so every restore went to nuget.org. Setting `NUGET_PACKAGES=/github/home/.nuget/packages` keeps packages between jobs. The same applies to npm_config_cache.

Also worth knowing: 21% of job wall time was queue time during bursty matrix fan-out, and WiFi broker timeouts (1,292 100 s timeouts in 30 days) cause retry storms.
