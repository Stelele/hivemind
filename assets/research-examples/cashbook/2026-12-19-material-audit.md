# Material Design audit (19 Dec 2026)

Prompt: audit everywhere the app breaks Material Design principles — visual, motion/feel, and UX,
including icons. Findings below, fixed-first.

## Fixed this session

1. **Transition flash (high).** The manifest used `android:Theme.Material.Light.NoActionBar`, whose
   white window background flashed through every screen change in dark mode. Now `values/themes.xml`
   (white) and `values-night/themes.xml` (slate-900 `#0F172A`) set a matching window background.
2. **No navigation motion (high).** `NavHost` used the default crossfade and no easing. Now a Material
   fade-through: new screen fades in over 220 ms (FastOutSlowIn), old screen fades out over 90 ms
   (LinearOutSlowIn), same on pop.
3. **Icons (flagged).** The six stroked/outlined glyphs are now filled Material symbols (`close`,
   `chevron_right`, `search`, `share`, `report` = bar-chart, `count` = calculate), matching the other
   six filled icons.
4. **Chip (built-in library).** The hand-rolled `Chip` is now Material's `FilterChip`, coloured to the
   app — it shows a checkmark on the selected chip.
5. **6 dp corners** → the Material 8 dp (`CashShapes.chip`).
6. **Saved notice** animates in/out (`AnimatedVisibility`).
7. **Tile amount auto-sizes** down to 9 sp so a long figure like `+1,465,400.79` shrinks instead of
   clipping.
8. **Report bars grow in** over 500 ms (FastOutSlowIn) instead of snapping to width; the tile move icon
   is 18 dp to sit with the `+`/`−` signs. (The category sheet was already a `ModalBottomSheet`, which
   slides in/out.)

## Open findings (priority order)

### Motion / feel (the "how things move" gap)
- **No micro-interactions.** There is no `AnimatedVisibility`, no animated state changes, no animated
  content transitions anywhere (grep for `animate*`/`Crossfade`/`Animated` returns nothing). Things
  appear/disappear instantly: the report's bars, the category sheet, the "Saved +X" notice, filter
  changes, the empty-start drawing. Material expects content to ease in/out, not pop.
- **No button-press feedback beyond the default ripple.** Filled buttons, chips and rows only ripple;
  no state-layer lift or scale. Acceptable, but flat compared to Material's pressed/elevated states.
- **No scroll-feel work.** Lists scroll instantly; no fling damping or overscroll tuning. Fine by
  default, but "feel" here is stock.

### Icons (the flagged area)
- **Mixed filled/outlined styles.** Six icons are filled (`ic_add`, `ic_back`, `ic_more`, `ic_move`,
  `ic_remove`) and six are stroked/outlined (`ic_close`, `ic_chevron_right`, `ic_count`, `ic_report`,
  `ic_search`, `ic_share`). Material is consistent: pick one style (filled is the Android default).
- **Hardcoded `#FFFFFFFF`.** Every vector hardcodes white fill/stroke instead of a tintable colour.
  They only render because `Icon` applies a tint; any icon used without a tint would be white-on-white.
- **Non-standard glyphs.** `ic_count` is a grid/ruler-like mark rather than the standard "calculate"
  (calculator) glyph one expects for "Count cash". `ic_report` is three bare strokes (bars) rather
  than the filled bar-chart glyph.
- **`empty_books` illustration** is a hand-drawn vector at 160×120; fine as art, but not a standard
  Material symbol.

### Static / component
- **6 dp corner radius** (`CashShapes.chip`) is off the Material 4/8/12/16 scale; the rest (8/8/12)
  are fine.
- **Public Sans font** replaces Roboto everywhere. This was Gift's explicit choice (bundled font), so
  it is a deliberate deviation, not an accident — flagging for completeness only.
- **`SummaryTile` move icon is 16 dp** and reads smaller/thinner than the neighbouring `+`/`−` signs;
  its optical size should match the amount text, not be a fixed 16 dp.

## Pass (checked, no violation)
- **Touch targets:** every clickable (`CloseButton`, `BackButton`, `MoreMenu`, `Chip`,
  `FilledActionButton`, form chips, record fields, entry rows) is ≥ 48 dp; list rows 56–72 dp.
- **Contrast:** money colours now meet 3:1 (bold/large) and body text 4.5:1 (ThemeTest).
- **Content descriptions:** signs/badges carry words for TalkBack; payment chips read
  "Payment method: X".
- **State-layer/ripple:** default Material ripple on all clickables.

## Recommendations
1. Adopt one icon style (convert the six stroked glyphs to filled) and drop the hardcoded white in
   favour of a tintable colour.
2. Add the standard Material motion where content appears/disappears (report bars, sheet, saved
   notice), and a consistent scale/fade for modal sheets.
3. Switch `ic_count` to the calculator glyph and `ic_report` to the filled bar chart.
4. 6 dp → 8 dp corners for chips; size the tile icon to the text.
