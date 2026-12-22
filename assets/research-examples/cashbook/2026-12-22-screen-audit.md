# Per-screen placement audit (22 Dec 2026)

Two vision audits of every screen, judged against the placement principles in
`2026-12-22-ui-placement-research.md`: the tablet layouts (from `docs/design/screens/`) and the
phone screens. Ordered most impactful first. Some captures are days old, so an item is marked
**[fixed since]** where later work already dealt with it, and **[check]** where it needs
re-verifying on the current build.

## The ten most impactful problems (cross-screen, merged)

1. **The amount input is invisible on three screens** (In form, Move, Count): a caret beside an
   icon, with the label parked at the far right. The single most important control in the app
   doesn't look like a control. Build one real amount field (currency prefix, value, label
   above, numeric keyboard) and reuse it. [ghost 0 helps, still not a field]
2. **The empty right pane never collapses on the tablet.** 360 dp is spent on "Pick an entry"
   while the middle summary truncates (`+1,465,539.3`) and the rail wraps. Define the contract:
   empty right pane → the ledger takes the width. [open]
3. **Chips carry four meanings with one look** (filter, option, navigation, action), and the
   selected state was absent. [fixed since: FilterChip + checkmark; keep auditing new chips]
4. **The date and the payment method are visually fused** in the In form ("Cash" sits beside the
   date; photo is unlabelled; no group labels). This is the user's own complaint. [open]
5. **Primary-action overload, no ranking, and Save enabled while empty**: 3–5 filled saturated
   buttons per screen; red means Out *and* Delete; Save commits nothing yet. One primary per
   screen, mute the rest, disable Save until valid. [open]
6. **The ledger bottom bar has three equal primaries** (In / Move / Out), with destructive Out as
   prominent as In. [open]
7. **Row anatomy leads with the type, not the content**, repeats a running balance on every row,
   and the day header carries no subtotal. One right-aligned number per row; balance on the
   day header or on demand. [open]
8. **Summary/row data is inconsistent**: `Moved` shows 130 in one place and −130 in others; the
   summary tile clipped its value. [tile clipped: fixed since; moved sign: open by design?]
9. **"All 4" is a meta-action inside the category value set.** [open]
10. **The Report is under-built**: no totals or net, bars normalized per section with no scale,
    no date range, a dead-end cash count, and in portrait 60% of the screen is empty with
    exports marooned at the bottom. [open]

## Tablet screens

### Sideways shell (rail | ledger | right pane)
- Empty right pane should collapse (see #2). [open]
- Same number, two signs: rail `Moved ↔130.00` vs strip `↔-130.00`; portrait shows `-130.00`. [open]
- Book card meta wraps around the balance ("Changed 22 | 130.00" then "min ago"). Clamp meta to one line. [open]
- Rail summary duplicates the middle strip (In/Out/Moved twice). [open]
- Four saturated primaries at once (New book, In, Move, Out); colour does double duty. [open]
- Detail pane omits category, payment, note and photo that the form captured; History repeats the timestamp already shown. [check: latest build may show more]
- Share as a full-width body button. [fixed since: header icon]
- Delete beside Edit at primary scale. [fixed since: both outlined; still equal weight]

### In form (right pane)
- Amount input invisible (see #1). [open]
- No chip shows selection. [fixed since]
- Date + Cash on one row; photo unlabelled; no group labels. [open]
- "All 4" reads as a category. [open]
- Save enabled with an empty amount; "Save & add another" wraps in a 360 dp pane. [label: fixed since, shrinks instead of wrapping]
- Category chips don't scale at 360 dp; a picker row would be more robust. [open]
- Middle-pane In/Move/Out stay active while a draft is open (a row tap can replace it; guarded now). [fixed since: discard prompt]

### Move form
- "To" rendered as a blank white pill in that capture (no name, no affordance). [check]
- Amount input invisible (see #1). [open]
- The rail mutates when the keyboard opens (cards vanish). [open]
- Save enabled with no amount and no destination. [open]

### Count cash
- Counted input is an invisible caret; no currency prefix. [open]
- No live over/short difference line. [open]
- "The app says" styled like an editable field. [open]
- Save enabled with nothing counted. [open]

### Report
- No totals or net per section. [open]
- Bars normalized per section, no axis. [open]
- "Whole book" with no range control; filter chips visible beside it implying they apply. [open]
- Portrait: content ends at ~40%, exports at the bottom. [open]
- Last cash count is a dead end (no action). [open]
- Two equal outlined exports, no primary. [open]

### Category sheet
- Selected category not indicated. [fixed since: ✓ + bold; opens on it now]
- Last row drawn under the system nav bar. [check: ModalBottomSheet insets]
- Sheet centred over the ledger rather than anchored to the form. [open]
- No Done/Cancel. [open]
- "Never" / "Once" unclear. [fixed since: "Never used" / "Used once"]

### Upright book (portrait)
- Chrome stack pushes the first row to ~45% of the screen. [open]
- Bottom In/Move/Out bar overlays the list (needs bottom content padding). [open]
- Selected book's balance shown twice. [open]
- "This week by category" lists "No category" twice with no in/out label. [open]
- "Paid by" column of em-dashes. [open]
- "Last cash count" card half the width for one empty line. [open]
- Filter chips mix type (In/Out/Moves) and time (This week). [open]
- "New book" as a book tab mixes create into navigation. [open]

## Phone screens

### Books home
- `In` stat clipped mid-digit. [fixed since: auto-sizing]
- Hero total right-aligned under a left-aligned label. [open]
- Hint says "Export them" with no export control nearby. [open]
- `Moved` glyph inline in the number. [fixed since: icon]
- Stat chips look tappable but are static. [open]
- "Your books" header has row-title weight. [open]

### Book page
- Three equal primaries at the bottom (see #6). [open]
- Balance and Report share a row in the data card. [open]
- Row anatomy (see #7). [open]
- "Today" header weakest element, no subtotal. [open]
- Filter chips mix type and time. [open]
- Mystery-meat `#` icon; search band competes with chips. [open]

### Entry form
- Amount doesn't look like an input (see #1). [open]
- Chip cluster merges four data types with no labels (see #4). [open]
- No selection state. [fixed since]
- "All 4" in the value set. [open]
- Note placeholder-only. [open]
- Save enabled with an empty amount. [open]

## Notes on the audit itself

- The `-light` tablet captures were byte-identical to the dark ones (the night-mode command hadn't applied when they were taken), so light-theme contrast was not actually reviewed. [worth re-capturing]
- One books capture showed a detail pane open while its README described the empty pane.

## What to fix first

1. One real amount field (In, Move, Count).
2. Date as its own labelled chip; payment methods under a "Paid by" label; photo labelled. (The user's complaint.)
3. Rank actions: one primary per screen; disable Save until valid.
4. Collapse the empty right pane on the tablet.
5. Row anatomy: one number per row, day-header subtotal.
6. Report: totals + net, one scale, range control, exports under the content.

## Status after the fix pass (22 Dec, branch fix/placement-audit)

**Fixed:** the amount field has a visible edge and a ghost 0; the date is its own labelled group with a calendar icon; payment methods are grouped; the photo is its own part; "All N" is a link; actions are ranked (In primary, Move tonal, Out outlined); Report is in the app bar; the day band carries the running balance; rows are 72 dp; the type and time chips are split; the Report shows section totals, one scale, a net card and a range control, with the exports under the content; the books hero is left-aligned; the section header is quiet; Export sits by the hint; the rail card no longer repeats the tiles; the chip row fades at its edge; the category sheet opens on the picked row and says "Never used"; ShareFileTest's flake is fixed at its root (waiting for the first screen).

**Declined, with reasons:**
- *Collapse the empty right pane*: Material's canonical list-detail layout keeps an empty detail pane; the audit's preference is not platform guidance.
- *Disable Save until valid*: GOV.UK's guidance is explicitly never to disable the submit button; the app refuses on submit with a specific message and keeps what was typed.
- *Unsigned move figure*: the reference app shows the signed net, and the balance it explains is signed.
- *A picker row instead of category chips at 360 dp*: the chips wrap and the picker is one tap behind "All N".
- *Skip the one-line History*: the detail screen's contract (and its tests) expect History always; it also carries the edit trail.
- *Swap affordance on Move*: there is no "from" picker to swap with.

**Still open:** the In/Out toggle inside the form, the move rail's keyboard behaviour, search prominence, the amount block's height, the portrait-tablet chrome stack, the picker's Done/Cancel and add hint, the "What" column header, and the remaining cosmetic minors.
