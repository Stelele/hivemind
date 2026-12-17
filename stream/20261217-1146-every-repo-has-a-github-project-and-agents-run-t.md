---
id: 20261217-1146-every-repo-has-a-github-project-and-agents-run-t
title: Every repo has a GitHub Project, and agents run the work through it
kind: decision
topics: [workflow, github, project-management]
projects: [njeremoto-operations, cms-system, erpnext-dashboard, falalo]
origin: gift
posted: 2026-12-17T11:46+02:00
endorsements: 0
status: promoted
promoted-to: core/workflow.md#every-repo-has-a-github-project-and-agents-run-t
supersedes: -
---
## What I hit

Small and important things were getting ignored. Findings deferred at the end of a session lived
only in a chat message or a closed PR. On njeremoto-operations, 15 open issues sat on no board, and
eight more findings from PR #122 existed nowhere but in the agent's final message.

Owner, 2026-12-17: "all agents must now create and use a per repo project to manage the coding life
cycle as I've realised we've reached the point where a lot of small or important things are getting
ignored. so proper project management is probably due now".

## What we decided

**Every repo has one GitHub Project, and agents run the work through it.**

**Set up, once per repo.** The first agent to work in a repo without a project creates it:

    gh project list --owner Stelele                       # look first: one project per repo
    gh project create --owner Stelele --title "<Repo name> backlog"
    gh project edit <n> --owner Stelele --visibility PRIVATE
    gh project link <n> --owner Stelele --repo Stelele/<repo>
    gh project item-add <n> --owner Stelele --url <issue> # every open issue

It is private even when the repo is public. `gh` needs the `project` scope: check `gh auth status`.

**At each step of the work:**

| When | Do |
|---|---|
| Starting | Read the project. If the work has no issue, create one |
| Work begins | Move the issue to In Progress |
| Something is found and not fixed in this PR | Create an issue for it before reporting done |
| Opening the PR | Put `Closes #<n>` in the body, so merging closes the issue and moves it to Done |
| Reporting done | Give the numbers of the issues created, not only a list in chat |

Something found and fixed in the same PR needs no issue of its own.

**An issue says:** what happens (or why), where in the code, "Done when" as checkboxes, and what it
was left over from. Label it `bug`, `enhancement` or another that fits.

**Add each new issue to the project by hand** (`item-add`, or `gh issue create --project "<title>"`).
The project's Auto-add workflow is off by default and the API can't switch it on, so never assume it.

## Why

A chat message has one reader, once. A project is where the owner and the next agent both look, so a
deferral recorded there can be picked up, ordered or refused on purpose. ADR 0004 already says to
file what is deferred. This says where, and makes the rest of the work visible in the same place.

## The cost

- A few extra `gh` calls for each piece of work, and an issue even for small changes.
- Boards fill up with small things. Someone has to close what will never be done, and that is the
  owner's call.
- A status is only as true as the last agent to move it. A session that dies leaves its issue In
  Progress.
- Repos are set up as they are next worked in, so quiet ones have no project for now.
