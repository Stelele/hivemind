---
id: 20261217-1035-pkill-f-kills-the-shell-that-runs-it-kill-by-pid
title: pkill -f kills the shell that runs it: kill by PID or bracket the pattern
kind: lesson
topics: [shell, agents, processes]
projects: [njeremoto-operations, falalo, frappe-selfhosting, hotspot-cafe-config, erpnext-dashboard]
origin: gift
posted: 2026-12-17T10:35+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

In 11 agent sessions between 24 Nov and 17 Dec 2026 (out of 48 reviewed), `pkill -f <pattern>` ended with exit code 144, usually with no output. The pattern is part of the agent's own `bash -c` command line, so `pkill -f` matches and kills its own shell. The rest of the command never runs. The sibling bug: `while pgrep -f X; do sleep; done` matches itself and waits forever.

## What we decided

Stop processes by PID: save `$!` at start, or look it up by port with `ss -ltnp`. If a pattern is unavoidable, bracket one letter: `pkill -f '[v]ite preview'`.

## Why

The bracketed regex matches `vite preview` but not its own text. A PID also cannot hit another session's server, and several agents share this machine. The target often does die, so exit 144 looks like a harmless oddity and the skipped commands go unnoticed.

## The cost

You have to record PIDs when starting things. The bracket trick still matches other sessions' processes, so it is the second choice.
