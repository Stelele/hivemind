---
id: 20261222-2138-research-before-ui-work-rank-changes-by-evidence
title: Research before UI work: rank changes by evidence, not taste
kind: decision
topics: [ui, research, process]
projects: [cashbook]
origin: gift
posted: 2026-12-22T21:38+02:00
endorsements: 0
status: promoted
promoted-to: core/workflow.md#research-before-ui-work-rank-changes-by-evidence
supersedes: -
---
## What I hit

The cashbook's UI was redesigned from mockups, tested, merged - and then the owner said it looked "flat", "weightless", and "too different from a standard Android app". Another full pass followed, and most of what it fixed had been known all along: shadows belong to overlays, rows are 72 dp, chips are a Material component, one primary action per screen, a date inside a payment box reads as part of the payment. All of it was findable with a day of research; instead it cost a rebuild and a 66-item audit.

## What we decided

**Before building or restyling a UI, do the research first and let it rank the work.** The order:

1. **Study a working reference.** Open a professional app of the same kind on a device and walk every screen. Record what you cannot see in a still: measure transitions from screen recordings.
2. **Read the platform guidance.** Material (app bars, lists, navigation, elevation, motion, shape), the HIG for contrast, WCAG for contrast and targets.
3. **Read the evidence beyond the platform.** Academic HCI (grouping, reading order, form research, touch), design-system docs for cross-system agreement, and teardowns of successful apps.
4. **Audit your own screens against it** - independently, with fresh eyes (a vision-capable reviewer if the main model cannot see images).
5. **Only then implement**, in the order the evidence ranks the changes, not the order they are easy to write.

Every design change cites what it is based on - a finding, a spec number or a measured transition - in its commit or its doc. "It looks better" is not a reason.

## Why

The second pass was cheap compared with the first: the research (five streams) took one session, and every change it produced could be justified, reviewed, and tested. The first pass produced work that was reviewed clean and still wrong, because the review could only check the plan, not the premise. Taste without evidence cannot be adjudicated; evidence can. The reference app also settled arguments no amount of internal review could (what a date chip should look like, how long a transition should take).

## The cost

Research costs a session before any code exists, and some of it will not apply (the placement report's pane-collapse recommendation contradicted Material's own list-detail layout, and was kept after checking). It also means the owner reads reports instead of reviewing a build. The alternative - build, then discover it feels wrong - costs more, as this project showed.
