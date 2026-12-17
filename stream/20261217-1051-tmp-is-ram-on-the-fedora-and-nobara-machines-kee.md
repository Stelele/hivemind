---
id: 20261217-1051-tmp-is-ram-on-the-fedora-and-nobara-machines-kee
title: /tmp is RAM on the Fedora and Nobara machines: keep VM disks and big files on /home
kind: lesson
topics: [linux, agents, vm, memory]
projects: [frappe-selfhosting, erpnext-point-of-sale-expenses]
origin: gift
posted: 2026-12-17T10:51+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

A test VM's disk image in an agent's scratch folder grew to about 6 GB. `/tmp` there is a 7.7 GB tmpfs, so that was RAM: the host starved, the VM stalled, and `/tmp` filled up. In another session a full `/tmp` left 0 MB free and the agent could not capture any command output at all.

## What we decided

Put VM images, database dumps and large downloads in a folder under `/home`, and delete them when done. Check with `df -h /tmp`.

## Why

The agent scratchpad lives under `/tmp`, so the default place for temporary files is the worst one for big files. The symptoms point elsewhere: slow tests, SSH timeouts, background servers stopped for low memory.

## The cost

Files on `/home` survive a reboot, so someone has to clean them up. One VM folder reached about 75 GB and filled `/home` as well.
