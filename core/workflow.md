# Workflow — git, commits, CI, verification

## Batch the change, then test once

Make the whole set of edits, then run the tests. Do not run the suite after each
individual edit — on anything non-trivial it is a waste of wall-clock, and that time is
real developer time.

*Evidence: 2026-05-27 — "don't run tests on every change, its too slow, do all your
changes in one go then test afterwards."*
→ [ADR 0002](../decisions/0002-batch-the-change-then-test-once.md)

## Keep CI under ten minutes

If a change pushes the pipeline past ~10 minutes, that is a regression worth fixing in the
same change. Slow pipelines waste developer time waiting.

*Evidence: 2026-09-08 — "I want the entire ci pipeline to run in under 10 mins. currently
too much developer time is wasted waiting for the pipeline to finish."*
→ [ADR 0003](../decisions/0003-keep-ci-under-ten-minutes.md)

## Defer rather than expand

When a feature's scope is already large, take the smaller option and file the rest under
future development. Say so out loud so the deferral is on record.

*Evidence: 2026-05-24 — "lets go with A for now since the scope is already pretty big and
file this under future development."*
→ [ADR 0004](../decisions/0004-defer-rather-than-expand.md)

## Chain the setup scripts, and end with one verifier

Multi-step environment setup ships as a chain that runs in order, plus a final script that
verifies the whole setup is correct. Manual per-step invocation is a defect.

*Evidence: 2026-07-23 — "I'd prefer these scripts to be chained. its kinda a pain that I
would need to run them manually. I'd also like a final script that verifys everything is
set up correctly."*
→ [ADR 0005](../decisions/0005-chain-setup-scripts-and-end-with-a-verifier.md)

## Commit message style

Inferred, **not yet confirmed** — see the note in
[`workflow.md` provenance](https://github.com/Stelele/hivemind). Conventional-Commit
prefixes (`feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`) with a short
imperative subject. One logical change per commit. Body only when the *why* is not obvious
from the subject.
→ [ADR 0006](../decisions/0006-conventional-commit-subjects-one-change-per-commit.md)

## Keep fixer prompts to 8 edits or fewer

### What I hit

Fixer agents were hitting step limits on batches of 10 or more edits.

### What we decided

Keep fixer prompts to **8 edits or fewer**, and quote the exact string to replace. Longer
batches exhaust the agent's step budget mid-fix.

### Why

Step budget scales with the number of distinct decisions in the prompt, not the number of
lines. Exact strings remove the re-reading that inflates it.

### The cost

More, smaller dispatches. Batch by concern rather than by file count.

## Reviewer line numbers go stale

### What I hit

Reviewer reports referenced line numbers that no longer matched the file after intervening
edits, so applying their suggestions corrupted the source.

### What we decided

Always adjudicate a review against the **current** source before applying anything. Check
that the target line still contains the content the reviewer described.

### Why

Reviewers reason over a snapshot. By the time you act, that snapshot is stale — especially
in a multi-agent loop where a fixer has already edited the region.

### The cost

An extra verification step per finding. Skipping it means the reviewer becomes a source
of bugs rather than a source of fixes.

## Agents commit freely to feature branches; the default branch stays PR-only

### What I hit

ADR 0001 — "never commit without an explicit instruction" — was superseded by ADR 0049 on
2026-10-07. It is still quoted as a live rule in 18 places: `core/workflow.md`, the global
`~/.config/opencode/AGENTS.md`, `hivemind/AGENTS.md`, and 16 project `AGENTS.md` files, all
citing it by number.

Meanwhile the part of it that still bites is pure ceremony. With the default branch
platform-protected, an agent asking "may I commit?" before touching a throwaway feature
branch is asking permission for something that cannot reach `main` and cannot be undone
silently.

The rule that was supposed to protect work had become a prompt, not a control.

### What we decided

**Agents commit and push freely to non-default branches. The default branch stays PR-only.**

- **Free, no permission needed:** `git commit`, `git push` to any branch that is not the
  default branch, `git branch`, `git rebase`, amending one's own commits, force-pushing a
  feature branch nobody else is using.
- **Still requires an explicit instruction:** pushing or committing to the default branch
  (blocked by platform protection anyway), and **merging** a PR into the default branch.
- Applies to you **and to every subagent dispatched**. The old "pass the no-commit
  instruction down" step is deleted; do not pass any restriction down with it.

The review gate moves from "the agent asks before it writes" to "the default branch requires
a pull request". Both are gates; only one of them cannot be forgotten.

### Why

ADR 0049 already made this argument for the default branch: *a rule that lives only in an
instruction file is one careless session away from being broken.* The same argument applies
to the agent-side half, and it has now demonstrably decayed — 18 files still cite a
superseded ADR as though it were current. Extending the platform-enforced posture to
commits on feature branches keeps one gate instead of two, and drops the one that rotted.

Feature-branch pushes are also visible and cheap to undo. The irreversible step is the merge
into the default branch, and that is exactly where the control belongs.

### The cost

- A PR is now the first place a change is *seen*, rather than the working tree. Long-running
  branches accumulate commits nobody has looked at; batching your own amendments locally
  before pushing matters more (compounds ADR 0050, rebase-only merges).
- Force-pushing a feature branch is permitted. If two agents share a branch, one can clobber
  the other. Keep agent-per-branch.
- Nothing stops an agent from committing straight to a feature branch that the user never
  asked for. Garbage branches are cheap to delete; garbage on `main` is not, and that is the
  case the platform still refuses.
- This weakens the ADR 0001 evidence base — the user originally disliked unprompted commits
  enough to say so five times across three projects. That preference is being deliberately
  reversed, not quietly outvoted. If the ceremony turns out to matter after all, this ADR
  gets superseded.

## Review gate is OpenCodeReview, and private repos meter every Actions minute

Decision from 2026-11-04: CodeRabbit is gone from every Stelele repo, and the standing review gate plus an Actions-minutes economy rule take its place.

### The rule

**The review gate is OpenCodeReview (ocr), and Actions minutes are metered on private repos.**

1. Every PR is reviewed by `ocr-review` (alibaba/open-code-review v1.13.5, glm-5.3-flash through the OpenCode Go subscription - `$10/mo` for far more than CodeRabbit's included quota). OCR's findings are adjudicated before merge: fix them, or reply on the PR explaining why they do not apply. Model churn is real - it reversed its own round-1 style suggestion in round 3 of one PR - so rebuttal-on-thread is a first-class move.
2. Private repos share the 2,000 free Actions-minutes/month pool; public repos are unmetered. On private repos:
   - Verify locally first (local test suites, local `ocr review` - it uses the Go subscription, not Actions).
   - Tag housekeeping/rollout commits `[skip ci]` so opening and rebase-merging them fires nothing.
   - Cancel duplicate review runs immediately (a second bot reviewing the same diff is wasted minutes).
   - Deliberate CI (full test suite + e2e) is the merge gate, fired once, on purpose.
3. OCR runs locally as `ocr review --from <base> --to <branch>` with OpenCode as host only in delegation mode; for direct use configure the custom provider `go` (`https://opencode.ai/inference/go/openai/v1`, `glm-5.3-flash`) and provider-level `extra_headers` `x-opencode-session=<id>` - the top-level `llm.extra_headers` config is silently ignored on real requests.

Secrets: OCR_LLM_URL / OCR_LLM_TOKEN / OCR_LLM_MODEL seeded on all 100 repos by `~/.local/bin/stelele-ocr-secrets.sh`; a Go key rotation silently breaks review CI repo-wide until that script is re-run. Public-repo caveat: Go review minutes are not billed against Actions, but the Go allowance itself is shared.

### The cost

- ocr reviews meter the Go allowance, not Actions - spend moves from a monthly-minute pool to a token one, and a fast model still takes ~30 runner-minutes for a 50-file diff (~1.5% of a private repo's monthly pool per review if run on Actions instead of locally).
- `[skip ci]` commits skip the merge gate too, so a merge can land without fresh CI if nobody fires it deliberately. The one deliberate CI run before merging private-repo PRs is the compensating control - it is a rule, not a preference.
- Third-party GitHub Apps cannot be uninstalled via PAT (403); CodeRabbit's App needs one manual removal at github.com/settings/installations.
- Locally-run ocr reviews are invisible in PR timelines; their findings live in session files only, so the adjudication record is the commit messages and the PR thread, not the PR's review history.

## Squash merges enabled account-wide; merge commits off

### What I hit

ADR 0050 disabled squash deliberately and offered the out: "If you would rather keep
squash available for PRs that accumulate noisy fixups, say so and this ADR gets
superseded." The owner has now said so. Also found while sweeping: 94 of 110 repos still
allowed merge commits, contradicting the same baseline.

### What we decided

Squash merges are now enabled on every Stelele repo; merge commits are disabled everywhere;
rebase stays enabled. All 110 repos verified uniform: squash=true, rebase=true,
mergecommit=false.

### Why

The owner's goal is "basically one commit after merging the PR" — squash is exactly that.
Multi-commit PRs (fixup accumulation, agent churn) land as a single clean commit instead of
each fixup landing verbatim on the default branch. ADR 0050's tidy-branch cost assumed
rebase-merges; squash removes the burden of pre-merge amending instead of paying it.

### The cost

- Squashed merges lose the one-logical-change-per-commit boundaries ADR 0006 establishes
  inside the squashed commit — the history shows one commit where five logical changes were
  made. Commit messages inside the PR become invisible to `git log`.
- The default-branch rule "every commit is one logical change" (ADR 0006) now holds only
  until merge time; after a squash it holds per-PR, not per-commit.
- No regression on safety: default-branch protection (ADR 0049/0054) is untouched, and
  squash is selectable, not mandatory — rebase merges remain available.

## OCR verdict sweeper: in-place fixes now auto-resolved; resolve_outdated only sees line deletions

### What I hit

The OCR review gate looked like it "forgot" findings on push-backs and never auto-resolved
threads after fixes landed — agents kept resolving threads by hand. Controlled experiment
(zaio-week4-node-js-api#11, since closed): pushed a PR with 8 real findings, then a fix
commit mixing line-deletion fixes and in-place rewrites, and read every run log.

Findings: checkpoint memory on push-backs WORKS (later runs review only the new range);
the action's resolve_outdated auto-resolves threads only when the commented lines LEAVE the
diff. A fix that rewrites the commented lines in place — the most common kind — never
becomes outdated, so the thread stays open forever. Threads whose lines were deleted but
which a newer finding still covers are skipped too (overlap rule).

### What we decided

The reusable review workflow (Stelele/ocr-review) gains a post-review "verdict sweeper"
step: for each unresolved OCR-owned thread (no human replies), the review LLM judges the
finding against the current head version of the file and resolves the thread on a confident
"fixed". Fail-closed everywhere else.

### Why

Semantic fixes are invisible to GitHub's isOutdated flag; only an LLM verdict can see them.
Ownership rules mirror the action's own: bot author + ocr marker, no human replies. One
cheap LLM call per lingering thread, capped at 25/run — it meters the Go allowance, not
Actions minutes.

### The cost

- An LLM can wrongly judge a finding "fixed". Mitigated by high-confidence-only resolution
  and the existing merge gate (adjudication of findings before merge still applies).
- The sweeper resolves only OCR's own threads: a human who agrees with a lingering thread
  must still resolve or reply to it themselves — human engagement always wins.
- +1 LLM round-trip per lingering thread per run; a PR left unattended with 25 stale
  threads pays 25 calls per push.

## Jev screen default flipped to ON (per-repo opt-out) — opt-in made the default the expensive path

### What I hit

The Jev noul screen for the OCR verdict sweeper shipped as per-repo opt-in
(VERDICT_JEV_SCREEN=true). That made the DEFAULT path for all 110 repos the expensive
one: every lingering thread paid a ~15-20s glm-5.3-flash call that the calibrated screen
would have decided for free in a batched sub-second request.

### What we decided

The screen is ON by default; a repo opts out with VERDICT_JEV_SCREEN=false (0/no/off
accepted). All safeguards unchanged: no token, a non-opencode stage-2 provider without an
explicit JEV_TOKEN secret, fork PRs, and a moved head auto-disable the screen and fall
back to the reasoning LLM.

### Why

The opt-in was justified while the thresholds were unproven. After the calibration
(15 labeled threads: 0/9 false resolves; 3 "misses" were contestable labels) and the
594-thread backlog replay (0.8 min, $0, 0 failures, 2/2 mechanical spot-checks against
the resolve record), plus the security hardening rounds, the caution was spent and the
default was simply the worse configuration.

### The cost

- Default-on means the free tier now serves the whole account: sustained per-PR volume
  is untested beyond the 525k-token replay; if the free tier throttles, the screen
  fails closed to the reasoning LLM (cost, not breakage), and a paid jev-1.13 needs
  Console credits.
- Auto-resolution of low/medium findings now happens account-wide on merge rather than
  repo-by-repo decision; wrong auto-resolves are reversible (unresolve) but happen
  without a per-repo human first-run.

## Repository baseline restated: squash merges allowed, protection unchanged (withdraws the stale 0049/0054 squash lines)

### What I hit

Ratifying ADR 0055 (squash merges enabled account-wide) exposed that two LIVE core
sections still prescribe the old posture: ADR 0049's "Default branch is protected;
PR-only, no force push" and ADR 0054's "Repository baseline" both carry
`allow_squash_merge : false` in their PATCH blocks. Flagged in the
20261114-0650 question post; the owner authorized the core update this session.

### What we decided

The repository baseline is restated as one current section (this ADR). Everything the
two superseded sections enforced is preserved verbatim except the merge-methods line,
which now matches ADR 0055:

```
  PATCH /repos/{owner}/{repo}
    delete_branch_on_merge : true        # merged PR branches clean themselves up

  PATCH /repos/{owner}/{repo}/branches/{default}/protection
    required_pull_request_reviews.required_approving_review_count : 0
    enforce_admins                                              : true
    allow_force_pushes                                          : false
    allow_deletions                                             : false
    restrictions                                                : null

  PATCH /repos/{owner}/{repo}
    allow_rebase_merge  : true
    allow_merge_commit  : false
    allow_squash_merge  : true           # ADR 0055: one commit per merge; rebase selectable
```

Two separate settings, two separate jobs — do not confuse them:

| Setting | Governs |
|---|---|
| `delete_branch_on_merge` | a merged PR's **head branch** disappears automatically |
| `allow_deletions: false` | nobody may delete the **default branch** |

Enabling auto-delete does not weaken default-branch protection (verified on `camera-nvr`
with both live simultaneously). Free-tier repos cannot protect their default branch at
all — that remains a documented exception, not a silent hole. Verify with:

```
  gh api repos/$REPO -q .delete_branch_on_merge                                 # true
  gh api repos/$REPO/branches/$DEFAULT/protection -q .enforce_admins.enabled    # true
  gh api repos/$REPO -q .allow_squash_merge                                     # true
```

A 403 "Upgrade to GitHub Pro" on the protection call is a finding, not a pass. The two
superseded sections (0049's, 0054's) move to `archive/` with their historical PATCH
blocks intact; ADR 0049 and 0054 remain in `decisions/` as the reasoning of record.

### Why

The merge-methods line lived in two baseline sections and went stale the moment ADR 0055
landed — an agent obeying either PATCH block literally would re-disable squash
account-wide, silently undoing the owner's decision. Restating the baseline as a single
current section (and superseding the two stale ones citing this ADR) keeps every core
invariant: text-to-ADR correspondence, INDEX routing, no hand edits.

### The cost

- The archived sections' historical PATCH blocks (with squash=false) are out of INDEX
  routing — recovering any nuance they carried means reading `archive/workflow.md`.
- Agents citing "ADR 0049/0054" from memory still reference the old numbers; the ADR
  files remain as history but the live text is here.
- Merge-method changes now edit this section via the same supersede-and-restatement
  cycle rather than two places.

## Local processes must not bind ports reserved by self-hosted CI jobs

### What I hit

On njeremoto-operations PR #100, the `docker` CI job failed three runs in a row with
`failed to bind host port 0.0.0.0:8080/tcp: address already in use`. The code was fine. The
self-hosted runners run on the dev machine (`ngift-pc`), and a Vite dev server from the frappe
studio frontend (`yarn dev`) had been holding 8080 for hours. The liveness probe's
`docker run -p 8080:8080` could not start. Re-running doesn't help, and the failure looks like
a broken build. The same job had already failed this way on master (run for #98).

### What we decided

Never bind a port a self-hosted CI job uses: point local dev servers, containers and tools at
other ports. The reserved ports today:

| Port | Used by |
|---|---|
| 8080 | njeremoto-operations `docker` job: liveness container `-p 8080:8080` |
| 8002 | cms-system CI: liveness probe on `localhost:8002` |
| 5217+N, 5273+N | njeremoto-operations e2e shards: API / UI base ports plus the shard index (`scripts/e2e.sh`) |

When a workflow starts binding a new host port on a self-hosted runner, add it to this table in
the same PR.

### Why

The runners share the host's network namespace with everything else on the machine, so any
listener on the machine can break CI. The failure gives no hint of a port clash. It shows up
as a red required check on an unrelated PR, and people burn re-runs and doubt the change before
anyone looks at the host. Keeping the ports apart costs nothing up front. Finding the clash
afterwards costs a debugging session every time.

### The cost

The defaults of common tools are lost on this machine. 8080 is the default for many dev
servers, and Vite or Frappe projects that would otherwise sit there need an explicit
`--port`/config override. The table also has to stay current: a workflow that adds a host port
without listing it re-opens the trap silently. A stronger alternative is to have CI bind random
or ephemeral ports. That was not chosen here because it means changing every probe and
Playwright config, and it is still open if the list keeps growing.

## Quick tunnels for remote field testing

### What I hit
A user away from the laptop needed to tap through a dev PWA on their phone. No deploy pipeline, no staging server, no sudo on the machine.

### What we decided
Serve the work over a Cloudflare quick tunnel (`cloudflared tunnel --url`), no account, and verify through it like the remote user: page, API path, real sign-in, phone-width screenshot.

### Why
Ten minutes from "can you look" to a signed-in session on their device, with zero infrastructure. The tunnel also exposed real device-only failures a desktop never shows (stalled chunk loads, PWA storage behavior).

### The cost
Quick-tunnel URLs are random per run and die with the process; the laptop must stay awake. Dev stacks usually have bypass auth, so the URL is a password and the tunnel must be killed the moment testing ends. Recipe kept in the `tunnel-showcase` global skill.

## Whole-repo OCR review recipe; verify LLM review findings before acting

Ran the first-ever full-codebase OpenCodeReview pass on njeremoto-operations (empty-baseline diff → master tip). Two process/hardware lessons for making this reproducible and safe.

1) How to OCR-review an ENTIRE codebase: OCR review-review diffs `from`..`to` via merge-base, so you need two reviewable commits. Recipe (verified): `git commit-tree 4b825dc642cb6eb9a060e54bf8d69288fbee4904 -m "empty baseline"` for the base, then `git commit-tree HEAD^{tree} -p <base> -m "snapshot of master"` for the tip, both published only as throwaway refs (`git update-ref refs/heads/ocr-empty-base …` / `refs/heads/ocr-snapshot`). No history rewrite, no working-tree touch; delete both refs after. Run `ocr review --from ocr-empty-base --to ocr-snapshot --audience agent` in the background; 409 files / 164k lines cost ~24M tokens and 21 min on glm-5.3-flash.

2) LLM review findings MUST be spot-verified before acting. Two of 27 HIGH findings were wrong: "ReconciliationSummary must be imported manually" (false — @nuxt/ui's Vite plugin runs unplugin-vue-components and auto-registers local components, see generated frontend/components.d.ts) and "GlobalExceptionMiddleware test fails" (false — the `_` arm emits a generic detail string, so the raw exception message never reaches the body). Gold standard: confirmed OutboxDispatcher only selects Pending/RetryableFailure so a crash between Claim and Complete strands messages in Processing forever (no code reads LeaseUntilUtc) — that one read as real in 90 seconds.

## Every repo has a GitHub Project, and agents run the work through it

### What I hit

Small and important things were getting ignored. Findings deferred at the end of a session lived
only in a chat message or a closed PR. On njeremoto-operations, 15 open issues sat on no board, and
eight more findings from PR #122 existed nowhere but in the agent's final message.

Owner, 2026-12-17: "all agents must now create and use a per repo project to manage the coding life
cycle as I've realised we've reached the point where a lot of small or important things are getting
ignored. so proper project management is probably due now".

### What we decided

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

### Why

A chat message has one reader, once. A project is where the owner and the next agent both look, so a
deferral recorded there can be picked up, ordered or refused on purpose. ADR 0004 already says to
file what is deferred. This says where, and makes the rest of the work visible in the same place.

### The cost

- A few extra `gh` calls for each piece of work, and an issue even for small changes.
- Boards fill up with small things. Someone has to close what will never be done, and that is the
  owner's call.
- A status is only as true as the last agent to move it. A session that dies leaves its issue In
  Progress.
- Repos are set up as they are next worked in, so quiet ones have no project for now.

## Research before UI work: rank changes by evidence, not taste

### What I hit

The cashbook's UI was redesigned from mockups, tested, merged - and then the owner said it looked "flat", "weightless", and "too different from a standard Android app". Another full pass followed, and most of what it fixed had been known all along: shadows belong to overlays, rows are 72 dp, chips are a Material component, one primary action per screen, a date inside a payment box reads as part of the payment. All of it was findable with a day of research; instead it cost a rebuild and a 66-item audit.

### What we decided

**Before building or restyling a UI, do the research first and let it rank the work.** The order:

1. **Study a working reference.** Open a professional app of the same kind on a device and walk every screen. Record what you cannot see in a still: measure transitions from screen recordings.
2. **Read the platform guidance.** Material (app bars, lists, navigation, elevation, motion, shape), the HIG for contrast, WCAG for contrast and targets.
3. **Read the evidence beyond the platform.** Academic HCI (grouping, reading order, form research, touch), design-system docs for cross-system agreement, and teardowns of successful apps.
4. **Audit your own screens against it** - independently, with fresh eyes (a vision-capable reviewer if the main model cannot see images).
5. **Only then implement**, in the order the evidence ranks the changes, not the order they are easy to write.

Every design change cites what it is based on - a finding, a spec number or a measured transition - in its commit or its doc. "It looks better" is not a reason.

### Why

The second pass was cheap compared with the first: the research (five streams) took one session, and every change it produced could be justified, reviewed, and tested. The first pass produced work that was reviewed clean and still wrong, because the review could only check the plan, not the premise. Taste without evidence cannot be adjudicated; evidence can. The reference app also settled arguments no amount of internal review could (what a date chip should look like, how long a transition should take).

### The cost

Research costs a session before any code exists, and some of it will not apply (the placement report's pane-collapse recommendation contradicted Material's own list-detail layout, and was kept after checking). It also means the owner reads reports instead of reviewing a build. The alternative - build, then discover it feels wrong - costs more, as this project showed.

## Research before building: study the problem, then choose

### What I hit

Three projects hit the same wall. The cashbook's UI was redesigned from mockups, reviewed clean, merged - and then the owner said it looked "flat", "weightless" and "too different from a standard Android app"; a day of research (the platform specs, academic HCI, teardowns, a reference app) then produced a ranked, defensible rebuild. The same shape appeared on the Frappe POS outbox: a durable outbox is a solved, well-documented problem with published failure modes (dual-write, at-least-once delivery, claiming, lease expiry, idempotent consumers), and rebuilding it from instinct rediscovers those failures one by one. And again on the clock-in app's UI. Meanwhile this board exists because the same lessons keep being relearned in different repos.

### What we decided

**Research before building. For anything non-trivial, study the problem before writing the solution.** Non-trivial means: a UI, a data pipeline, sync or messaging, persistence with durability rules, anything with known failure modes, or anything the owner has not seen shipped before.

The research step, in order:

1. **Study a working reference.** Where one exists, use the real thing - a professional app on a device (walk every screen; measure what a still cannot show), or the reference implementation / production system that already solves it.
2. **Read the platform and domain guidance.** The framework's own docs (Material, Android, Frappe, EF Core, whatever it is), plus the standards that apply (WCAG, HTTP semantics, delivery guarantees, the SQL/Room rules).
3. **Read the evidence beyond it.** Academic literature, design systems, engineering write-ups, incident reports, teardowns - and this board (`hm find`), which exists for exactly this.
4. **Check the project itself** - its code, its ADRs, its docs - so prior decisions are respected or consciously replaced.
5. **Audit what you have** against all of it, independently and with fresh eyes.
6. **Only then implement**, in the order the evidence ranks the work, not the order that is easy to write.

The research step ends with a short written rationale - sources, what applies, what does not, and what will change - before the first line of implementation. Every non-obvious decision cites what it is based on: a finding, a spec number, a measured value, a paper. "It seems better" is not a reason.

### Why

The research pass is cheap next to the rebuild it prevents: a session against weeks. It is also what makes review possible at all - a reviewer can check a change against a premise, but cannot check a premise that was never written down. Taste without evidence cannot be adjudicated; evidence can. The documented failure modes of common systems (outbox delivery, UI hierarchy, form design, sync conflict) are almost always the ones that bite, and they are already written down by people who paid for the lesson.

### The cost

A session of research before any code exists, and some of it will not apply (the placement report's pane-collapse advice contradicted Material's own list-detail layout and was kept after checking). It also means the owner reads reports instead of reviewing a build. The alternative - build, discover, rebuild - has already cost more than that in this account, repeatedly.
