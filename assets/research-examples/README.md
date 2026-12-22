# Research examples

What "research before building" (ADR 0064) looks like in practice: the real research outputs
from three projects, kept as the depth to aim for.

Each set has the same shape: several narrow research streams written as notes, then one
synthesised report that ranks what to do.

## cashbook (Android cashbook, Kotlin + Compose)

- `2026-12-21-ui-weight-research.md` - five streams on visual weight and depth: platform design systems, academic perception literature, finance-app teardowns, Android design history, and a flat/floating diagnosis. Ends with a ranked rework list.
- `2026-12-22-ui-placement-research.md` - five more on component placement and form hierarchy (forms, screen placement, academic literature, money-app add flows, sticky behaviour), with a concrete critique of our own form and a P0/P1/P2 list.
- `2026-12-21-reference-study.md` - a professional app walked screen by screen on a device, with transitions measured from recordings.
- `2026-12-19-material-audit.md`, `2026-12-22-screen-audit.md` - independent audits of our own screens against the principles.
- `2026-12-22-ui-ux-research.pdf` - the readable PDF version with before/after captures.

## clock-in-out-app (teacher attendance)

- `Teacher clock in systems Zimbabwe.md` - the synthesised report.
- `zimbabwe_education_context.md`, `zimbabwe_tech_constraints.md`, `existing_clock_in_solutions.md`,
  `teacher_attendance_performance.md` - the four research streams it was built from
  (domain context, local technical constraints, prior solutions, and the performance literature).

## pos_outbox (Frappe POS, durable outbox)

- `sync-engine-lessons-report.md` - the synthesised report on what sync engines teach.
- `database_sync_platforms.md`, `offline_pos_and_payments.md`, `papers_and_theory.md`,
  `product_sync_engines.md`, `sync_case_studies.md` - the streams: existing platforms, offline POS
  and payments practice, papers and theory, product sync engines, and real case studies.

## What to notice

- The streams are written first, separately, each with sources - then synthesised into one ranked report.
- The report names what it did **not** find, not just what it did.
- The research is checked against our own product (the audits), not only against the world.
- The output is a decision order, not an essay: what to change first, and why.
