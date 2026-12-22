# Build weight from hierarchy, not shadows

A cashbook that looks flat and "floating" almost never lacks shadows; it lacks a ranked hierarchy the eye can parse at a glance. Across academic perception research, Material 3's own depth model, finance-app teardowns and fifteen years of Android design history, the same recipe recurs: establish grouping with space, rank content with type and contrast, separate regions with one tonal step, use a border where an edge must be precise, and reserve real shadow for surfaces that float above the page and can be dismissed. Professional money apps are distinguished less by their components than by numerical discipline: one hero number per screen, tabular figures, right-aligned signed amounts, and a colour system where red and green mean something. The "not Android" feeling is usually dimensional rather than chromatic: a 48dp homemade header, 48dp list rows, a 56dp icon-only navigation bar and a 40dp FAB are off the Material spec even when the palette is right. The prioritised rework order at the end starts with the surface ladder and list anatomy because those two changes buy the most perceived weight for the least risk.

## First impressions form in 50 milliseconds, and they read hierarchy, not decoration

The evidence that visual quality changes how usable an app *feels* is strong, but it cuts both ways. In the original ATM study, beauty and apparent usability correlated at **r = .59** while "inherent" usability factors barely correlated at all ([ACM DL](https://dl.acm.org/doi/10.1145/223355.223680)). A later study with 132 participants found **r = .66** between aesthetics and perceived usability after use, and the striking detail was that the aesthetics manipulation moved post-use usability ratings while the actual usability manipulation did not ([DOI](https://doi.org/10.1016/S0953-5438(00)00031-X)). Replications land anywhere from **r = .19 to .92** depending on product and measures, so the honest reading is that beauty buys goodwill and tolerance for friction, not task performance ([CHI 2023 EA](https://dl.acm.org/doi/full/10.1145/3544549.3585739)). For a cashbook, that means the first screen has to look trustworthy before a single transaction is tapped.

Those first impressions form almost instantly. Lindgaard and colleagues found visual appeal was judged after **50 ms** exposure and correlated with 500 ms judgements at **r ≈ .95** for group averages, with the paper's own caveat that this was a correlation on extreme good/bad pages, not a perceptual threshold ([Taylor & Francis](https://www.tandfonline.com/doi/full/10.1080/01449290500330448)). Reinecke et al. then showed that measured visual complexity and colourfulness explain roughly half the variance (**R² ≈ .48**) in aesthetic appeal at 500 ms across 450 websites ([CHI '13](https://dl.acm.org/doi/10.1145/2470654.2481281)). The practical implication is unusual: your polish budget is best spent on the static first frame, and every extra border, shadow, font and accent colour competes with the hierarchy you are trying to create.

Flatness itself is not the enemy; flatness that removes the signifiers of interactivity is. NN/g's eyetracking experiment with 71 users found that weakly signified buttons and links took **22% longer** to locate and produced **25% more fixations** ([NN/g](https://www.nngroup.com/articles/flat-ui-less-attention-cause-uncertainty/)). A controlled comparison of flat versus traditional icons found flat icons took roughly **twice as long** to search and raised cognitive load ([Springer](https://doi.org/10.1007/978-3-319-22668-2_10)). The opposite overcorrection fails too: neumorphism's shadows are too low-contrast to read as tappable, which is why it is criticised for ambiguous clickability even when it scores well on subjective appeal ([NN/g](https://www.nngroup.com/articles/skeuomorphism)). The workable position is "flat 2.0": flat fills and type, with one deliberate cue per interactive element.

Depth, when used, works because the visual system combines redundant cues rather than trusting a single one. In AR grasping experiments (1,620 grasps), adding drop shadows improved depth estimation and cut completion times ([PubMed](https://pubmed.ncbi.nlm.nih.gov/32365021)); in mid-air button studies, adding a cast shadow more than doubled perceived depth (**0.48 cm to 1.09 cm, d_z = 1.13**) ([VRST 2025](https://dl.acm.org/doi/10.1145/3756884.3765994)). Shading gradients are processed preattentively and read as raised, but become distractors when overused ([SAGE](https://journals.sagepub.com/doi/10.1177/1541931213601077)). The craft translation is one light source, a tight contact shadow plus a soft ambient one, and restraint.

Type, contrast and touch are the cheap levers. Dyson & Haselgrove found **~55 characters per line** maximised comprehension, while 100-character lines were read faster but liked least ([DOI](https://doi.org/10.1006/ijhc.2001.0458)); on a 360dp phone at 16sp you are already near 40–50 characters, so the mobile risk is cramped leading rather than overly long measure. WCAG sets the floor at **4.5:1 for normal text, 3:1 for large text and meaningful UI boundaries** ([WCAG 2.2](https://www.w3.org/TR/WCAG22/)). Touch has its own floor: finger pointing carries an irreducible error of **~0.94–1.5 mm** on top of Fitts's law ([CHI '13](https://dl.acm.org/doi/10.1145/2470654.2466180)), which is why 48dp (≈9 mm) is the Android minimum and why **9.2 mm (≈58dp)** proved "sufficiently large" for one-handed thumb use in the 2006 MobileHCI study ([MobileHCI 2006](https://dl.acm.org/doi/10.1145/1152215.1152260)).

## Material 3 already ships a depth ladder most apps never climb

In 2023 Material decoupled surface colour from elevation. Instead of tinting `surface` as elevation rises, M3 ships five fixed `surfaceContainer*` tones plus `surfaceDim`/`surfaceBright`, chosen by emphasis rather than by z-height ([M3 blog](https://m3.material.io/blog/tone-based-surface-color-m3)). The baseline light tones are **98 / 96 / 94 / 92 / 90** for `surface` through `surfaceContainerHighest`; dark is **6 / 10 / 12 / 17 / 22** ([Material Components Android](https://github.com/material-components/material-components-android/blob/master/docs/theming/Color.md)). The old `surfaceTint` overlay is explicitly deprecated in favour of these roles ([M3 Elevation tokens](https://m3.material.io/styles/elevation/tokens)), which is why raising a card's elevation used to change its colour and no longer should.

Material keeps six elevation levels at **0/1/3/6/8/12dp**, but only 0–3 are resting levels; 4 and 5 exist for hover, focus and drag. A FAB and modal dialog rest at level 3 (6dp), a navigation bar and menu at level 2 (3dp), an elevated card or modal bottom sheet at level 1 (1dp), and filled or outlined cards at level 0 ([M3 Elevation tokens](https://m3.material.io/styles/elevation/tokens)). The ladder is deliberately short: Material's own guidance says "less is more" because fewer shadow levels give each one more power to direct attention ([M3 Applying elevation](https://m3.material.io/styles/elevation/applying-elevation)). Depicting elevation requires an edge, an overlap or a distance cue, expressed by tonal difference, shadow or scrim; in dark mode the same levels become lighter containers because a black shadow on near-black is invisible.

Across design systems the precedence is remarkably consistent: **space first, then type, then surface tone, then border, then shadow**. Northbridge ranks them exactly that way, reserving shadow for elements that genuinely float above the page ([Northbridge Logic](https://brand.northbridgelogic.com/elevation)); Adam Arant's practitioner rules reach the same order and add that a border is the only cue that survives forced-colors mode and the only one that identifies an empty input, which is why WCAG 1.4.11's 3:1 requirement lands on it ([Adam Arant](https://adamarant.com/en/blog/border-vs-shadow-in-ui-when-each-wins-and-when-a-fill-does)). The dismissibility test resolves most remaining cases: if a surface can be dismissed or overlaps the page, it gets a shadow; if it is simply part of the page, it gets a border or a tone step ([Borneo Design System](https://nexbooth.app/docs/foundations/elevation)). Atlassian warns that raised elevations create visual noise; Carbon uses four layered tones instead of shadows for most hierarchy; Fluent splits every shadow into a sharp directional key plus a soft ambient layer ([Atlassian](https://atlassian.design/foundations/elevation), [Carbon](https://www.carbondesignsystem.com/building-blocks/foundations/color/overview), [Fluent 2](https://fluent2.microsoft.design/elevation/)).

Apple reaches the same restraint from a different direction. Its materials create depth *between functional and content layers*, hierarchy should come from layout and grouping rather than decoration, and stacking glass on glass is explicitly discouraged ([HIG Materials](https://developer.apple.com/design/human-interface-guidelines/materials), [WWDC25](https://developer.apple.com/videos/play/wwdc2025/356/)). On Android, the equivalent of that floating functional layer is `surfaceContainer` bars plus correct insets, not an imitation of blur.

## Money apps look expensive when the numbers behave

Cash App, Monzo, Revolut, Wise and Google Wallet converge on the same skeleton: one dominant number, the core action within thumb reach, a ledger-like transaction list, and colour restricted to meaning ([ux.center](https://ux.center/en/guides/mobile-banking-ux), [Wandr](https://www.wandr.studio/blog/fintech-mobile-app-design)). Cash App's home is essentially a calculator keypad with no hamburger menu, so the app gives feedback from the first frame ([IXD@Pratt](https://ixd.prattsi.org/2018/01/design-critique-cash-iphone-ios-application)). The differentiator is not feature count but restraint and detail on the few screens people use daily.

A finance row needs exactly four things, in priority order: **merchant name, category icon, amount, date/status** ([Empire UI](https://empire-ui.com/blog/fintech-dashboard-ui)). Typical rows carry a **36–40px round icon, a 15px title, a 13px grey subtitle** and a right-aligned signed amount, grouped under Today/Yesterday headers with status chips only when the state is exceptional ([Brainy Papers](https://brainy.ink/paper/expense-tracker-app-design), [WebberUI](https://webberui.com/docs/transaction-list)). Amounts should be tabular everywhere: proportional digits make `$1,111.11` look narrower than `$888.88`, whereas tabular digits let width encode magnitude before you read the number ([Serge Gatezh](https://gatezh.com/posts/money-on-screen)). Right-align, use a true minus rather than a hyphen, keep one precision per currency, and never grey the cents ([ANODA](http://www.anoda.mobi/ux-blog/expert-finance-design-ideas)). The hero balance gets a **34–40pt display style** while everything else stays at 15pt or below; if two numbers compete at the same size, one is wrong ([DPOP Studio](https://dpopstudio.co/blog/personal-finance-app-ui-checklist-budget-screens-finplan)). Never truncate money: shrink the style variant instead, because truncated money is worse than small money ([DPOP Studio](https://dpopstudio.co/blog/personal-finance-app-ui-checklist-budget-screens-finplan)).

Colour should encode meaning, not brand mood. Green and red belong to gains and losses only; normal spending reads as neutral text with a minus, and red is reserved for failed payments, overdue bills and fraud ([Viola UI](https://violaui.com/blog/finance-ui-checklist), [Saurabh Yadav](https://saurabhyadav.design/blog/color-psychology-fintech-apps/)). Cash App uses a single action green only on interactive or must-notice elements and never on large fills, which is what makes it read as designed ([Mozaika](https://mozaika.design/website/cash-app-mobile)). The core cashbook flow should be a bottom keypad with live grouping, a fixed currency symbol so digits never jump, hold-to-repeat delete and a CTA that reads back the amount ([Zyeon UI](https://ui.zyeon.ai/docs/mobile/amount-keypad), [DPOP](https://dpopstudio.co/blog/designing-money-transfer-flows-digipay-fintech-ui-kit-notes)), with swipe-to-delete backed by a five-second Undo instead of a confirmation dialog ([Envydesign](https://envydesign.jp/patterns/en/touch-swipe-undo), [NN/g](https://www.nngroup.com/articles/contextual-swipe/)).

The redesign case studies are cautionary. Revolut's home was so dense with equally weighted CTAs that an independent teardown described the reviewer as "stun-locked" ([Nimble Studio](https://www.nimblestudio.com/story/dissecting-the-app-revolut)); Revolut 10's answer was simplification plus personalisation ([Revolut](https://www.revolut.com/news/revolut_launches_revolut_10_as_it_targets_primary_accounts_and_passes_35m_customers_worldwide)). Monzo's 2022 evolution rejected "a new tab for every feature" and measured change aversion over 30 days because session time rose **11% by day 2** and had recovered by day 14 ([Monzo](https://monzo.com/blog/how-we-measured-change-aversion-with-our-new-home-screen)). YNAB's 2021 mobile redesign drew complaints for removing red from negatives, grey text on white and keypad outlines ([r/ynab](https://www.reddit.com/r/ynab/comments/om3x0b/compiling_feedback_on_ynab_design)): readability regressions are the predictable side effect of a restyle. Wise treated motion as a first-class foundation with "natural pace" and "a sense of physical weight" ([Wise Design](https://docs.wise.design/foundations/motion-system)).

Amateur finance apps fail in a predictable order: proportional digits and ragged amount columns, grey-on-white secondary text, too many equally weighted elements on Home, gradients and shadows on everything, and a five-column 9px table where a four-row list would do ([Brainy Papers](https://brainy.ink/paper/expense-tracker-app-design), [r/UI_Design](https://www.reddit.com/r/UI_Design/comments/10j410v/working_on_a_finance_app_any_ui_suggestions), [Revue](https://www.revuesuite.com/blog/fintech-app-design-mistakes)). Dark mode has its own rules: at least three distinct tones, **7:1 for primary body text**, desaturated accents, and retuned red/green rather than the light-mode values ([Monk Creatives](https://monkcreatives.com/a-practical-dark-mode-design-playbook-for-fintech-startups), [Wandr](https://www.wandr.studio/blog/dark-mode-fintech-dashboard-design)). CashBook's own Play reviews complain that the latest dark theme is "excessively dark" and that amounts and categories are hard to read ([Google Play](https://play.google.com/store/apps/details?hl=en_NZ&id=com.cashbooknew)): in a money app, trust is a visual judgement.

## "Too different from Android" is a dimension problem, not a colour problem

Android's design history is a pendulum, and each era fixed the most visible weakness of the last. Holo (2011) brought Roboto and a hard-wired neon blue accent; Material (2014) restored depth through paper-like surfaces and shadows; M2 (2018) added theming flexibility; Material You (2021) flattened the depth into rounded tonal surfaces; and M3 Expressive (2025) re-added shape, spring motion and emphasised type after Google's largest research effort to date ([Android Central](https://www.androidcentral.com/android-ui-design-holo-material-design-material-you), [Google Design](https://design.google/library/material-design-eras), [M3 blog](https://m3.material.io/blog/building-with-m3-expressive)). The recurring lesson is that every swing leaves a usability gap the next era partially restores. Users, meanwhile, consistently punish apps that look like ports from another platform: the r/androidapps sentiment was that a non-Material app gets ignored in favour of one that follows the platform ([r/androidapps](https://reddit.com/r/androidapps/comments/2stbjv/is_anyone_else_tired_of_the_apps_which_are_just)).

The "not Android" feeling is usually measurable. A **48dp** homemade header with 18dp icons, **48dp** list rows with 12dp insets, a **56dp** icon-only bottom bar and a **40dp** circular FAB are all off-spec even if the colours are Material. The spec numbers are: a **64dp** small top app bar (16dp horizontal padding, 24dp after the leading button, 8dp between actions), **56/72/88dp** list rows with 16dp sides, an **80dp** navigation bar with a **64×32dp** indicator, a **56dp** FAB with a 16dp corner at level 3, and shape radii of **12/16/28dp** for cards, FABs and sheets ([M3 App bars](https://m3.material.io/components/app-bars/specs), [M3 Lists](https://m3.material.io/components/lists/specs), [M3 Navigation bar](https://m3.material.io/components/navigation-bar/specs), [M3 FAB](https://m3.material.io/components/floating-action-button/specs), [M3 Shape](https://m3.material.io/styles/shape/corner-radius-scale)). A legacy `ActionBar` or a custom `Row` header is the main source of the "2014 Android app" look; `Scaffold` + `TopAppBar` fixes both the height and the status-bar gap ([md3.io Top app bar](https://md3.io/docs/components/top-app-bar)).

Platform fit also means edge-to-edge. Once you target SDK 35 on Android 15+, the app draws behind the system bars whether it wants to or not, so insets become the app's job ([Android Developers](https://developer.android.com/develop/ui/views/layout/edge-to-edge)). Transparent bars, `Scaffold` inner padding, `LazyColumn(contentPadding = …)`, `clipToPadding = false` and safe-drawing insets are the modern pattern; hardcoded status-bar heights and solid coloured bars are the tell. Motion is part of the language too: Material's duration tokens run from **short 50–200 ms** to **extra-long 700–1000 ms**, with standard easing `cubic-bezier(0.2, 0, 0, 1)` ([Material motion tokens](https://tokencatalog.dev/md3/styles/motion/overview/sets/md.sys.motion)), and **150–300 ms** covers most UI transitions. Predictive back and shared-element transitions are what make navigation feel native ([Predictive back](https://developer.android.com/design/ui/mobile/guides/patterns/predictive-back), [Shared elements](https://developer.android.com/develop/ui/compose/animation/shared-elements/navigation)). On large screens, adaptation is expected: window size classes at **600/840/1200dp**, a navigation rail instead of a bottom bar, and list-detail layouts rather than stretched phone UI ([Window size classes](https://developer.android.com/develop/ui/views/layout/use-window-size-classes)).

## Conclusion: the rework order, highest impact first

The ranking below optimises for perceived weight gained per unit of risk. The first four items fix most of both complaints — "flat" and "not Android" — because they are largely the same fix: use Material's own ladder and dimensions instead of custom chrome. The values are spec numbers from the sources above.

| # | Change | Why it ranks here | Concrete target |
|---|--------|-------------------|-----------------|
| 1 | Surface ladder | Every region currently sits on one tone, so nothing has an edge | `surface` page → `surfaceContainerLow` cards → `surfaceContainer` bars → `surfaceContainerHigh` sheets/inputs → `surfaceContainerHighest` dialogs |
| 2 | List anatomy and chrome | "Not Android" is mostly dimensions | 72dp two-line rows, 16dp sides, 24dp leading; 64dp `TopAppBar`; 80dp `NavigationBar` with indicator |
| 3 | Typography | Hierarchy is the actual "weight" | Hero 34–40pt; `bodyLarge` 16 for row titles, `bodyMedium` 14 support, `labelSmall` 11 meta; ≥4sp jumps; tabular figures |
| 4 | Spacing rhythm | Grouping must precede decoration | 4dp scale on an 8dp grid; group gaps at most half of section gaps |
| 5 | Borders and dividers | Cheapest durable edge in both themes | 1dp `outlineVariant`; inset dividers; never border + shadow + saturated fill together |
| 6 | Shadow policy | Shadows are either absent where needed or piled on cards | 0dp on cards/bars; 6dp only FAB/dialog; 3dp menus; 0dp in dark mode |
| 7 | Interaction states and keypad | Money apps are judged at entry time | Pressed/ripple states, bottom keypad, swipe + Undo, haptics |
| 8 | Motion | Polish multiplier once the static frame is right | 150–300 ms tokens, predictive back, shared elements |
| 9 | Dark mode hardening | Easiest area to regress after a restyle | 3+ tones, 7:1 body text, retuned red/green, no pure black |

### 1. Surface ladder

| Layer | Role (both modes) | What goes there |
|-------|-------------------|-----------------|
| Page | `surface` | Scaffold background, settings background |
| Grouped content | `surfaceContainerLow` | Cards, inset list groups, summary tiles |
| Persistent bars | `surfaceContainer` | Scrolled top app bar, navigation bar, sticky headers |
| Sheets, menus, inputs | `surfaceContainerHigh` | Modal sheet, dropdown, search and text fields |
| Dialogs | `surfaceContainerHighest` | Dialogs, popovers |

- Step exactly one role between adjacent layers; a card on a page is one step, a sheet over a card is one more.
- Reference tones: light **98/96/94/92/90**, dark **6/10/12/17/22** ([Material Components](https://github.com/material-components/material-components-android/blob/master/docs/theming/Color.md)).
- In dark mode set `shadowElevation = 0.dp` and step the container up instead; never use `Color.Black`; never dim text with alpha (use `onSurfaceVariant`).
- If two adjacent roles are indistinguishable in your scheme, add the 1dp border rather than a shadow. One secondary system uses **ΔL ≥ 0.03** as the threshold for a tone step to read ([VegaStack](https://design.vegastack.com/docs/foundations/elevation)).
- Verify with the default seed and with dynamic colour, in both themes.

### 2. List anatomy and chrome

| Element | Value |
|---------|-------|
| Row height | 56dp one-line / 72dp two-line / 88dp three-line ([M3 Lists](https://m3.material.io/components/lists/specs)) |
| Side padding | 16dp leading; 16dp trailing content (24dp for list trailing elements) |
| Vertical padding | 8dp (12dp for three-line) |
| Leading | 24dp icon, 40dp avatar, 56dp image |
| Headline | `bodyLarge` 16/24, `onSurface` |
| Supporting | `bodyMedium` 14/20, `onSurfaceVariant` |
| Meta / overline | `labelSmall` 11/16 500, `onSurfaceVariant` |
| Divider | 1dp `outlineVariant`, inset to the text keyline |
| Touch target | ≥48dp with ≥8dp separation ([Google Accessibility](https://support.google.com/accessibility/android/answer/7101858)) |
| Text keyline | 16 + 24 + 16 = **56dp** after a 24dp icon; **72dp** after a 56dp leading slot |

- Replace the custom header with a **64dp `TopAppBar`**, `titleLarge` title, 16dp padding, 24dp after the leading button ([M3 App bars](https://m3.material.io/components/app-bars/specs)).
- Replace the bottom bar with **`NavigationBar`**: 80dp, 24dp icons, 64×32dp indicator, `labelMedium`, `surfaceContainer` container, `secondaryContainer` indicator, filled icon + bold label when selected ([M3 Navigation bar](https://m3.material.io/components/navigation-bar/specs)).
- FAB: **56dp, 16dp corner, level 3, 16dp from the edge**; medium 80dp and large 96dp only if the screen genuinely needs them ([M3 FAB](https://m3.material.io/components/floating-action-button/specs)).
- Money rows: 36–40dp round category icon, title, subtitle, right-aligned signed tabular amount, date headers, a pending chip only when pending. Swipe 1–3 actions with icon + text, a haptic at the commit threshold, and a **≥5 s Undo** snackbar above the bar; mirror the actions in a long-press menu ([Envydesign](https://envydesign.jp/patterns/en/touch-swipe-undo)).
- Keypad: 3×4, **64dp keys, 8dp gutters, 48dp amount field**, fixed currency symbol, live grouping on every press, hold-to-repeat delete, labelled keys, auto-scaling amount ([DPOP](https://dpopstudio.co/blog/designing-money-transfer-flows-digipay-fintech-ui-kit-notes), [Zyeon UI](https://ui.zyeon.ai/docs/mobile/amount-keypad)).

### 3. Typography

| UI element | Style | Colour |
|------------|-------|--------|
| Screen title | `headlineSmall` 24/32 or `titleLarge` 22/28 | `onSurface` |
| Hero balance | `displaySmall` 36/44 or `headlineLarge` 32/40, tabular | `onSurface` |
| Section header | `titleMedium` 16/24 500 or `labelLarge` | `onSurfaceVariant` |
| Row title | `bodyLarge` 16/24 | `onSurface` |
| Supporting text | `bodyMedium` 14/20 | `onSurfaceVariant` |
| Meta / timestamp | `labelSmall` 11/16 500 | `onSurfaceVariant` |
| Button | `labelLarge` 14/20 500 | `onPrimary` |
| Nav label | `labelMedium` 12/16 500 | `onSurfaceVariant` / `onSecondaryContainer` |

- Adjacent styles must differ on **at least two of three axes**: size (≥4sp), weight (400 → 500/600) or colour (`onSurface` → `onSurfaceVariant`). A 14 → 15sp jump is invisible.
- No more than **three text styles per row or card**; keep M3 line heights.
- Money always uses tabular figures: `TextStyle(fontFeatureSettings = "tnum")` (Roboto has the feature; many display fonts silently ignore it) ([Android Developers](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/TextStyle.html)). Right-align, true minus, fixed decimals, full-contrast cents.
- One hero number per screen at 34–40pt; everything else at 15pt or below ([DPOP](https://dpopstudio.co/blog/personal-finance-app-ui-checklist-budget-screens-finplan)).
- Body text ≥12sp (prefer 16sp) and layout must survive 200% font scaling ([Android Developers](https://developer.android.com/design/ui/mobile/guides/foundations/accessibility)).

### 4. Spacing

- Standardise on **2, 4, 8, 12, 16, 24, 32, 48dp**; 8dp for layout, 4dp for icons and type ([Material Spacing](https://material.io/design/layout/spacing-methods.html), [Android Grids](https://developer.android.com/design/ui/mobile/guides/layout-and-content/grids-and-units)).
- Proximity ladder: icon ↔ label **4–8dp**; title ↔ supporting **2–4dp**; label ↔ input **4–8dp**; inside a card/row **8–16dp**; sibling cards **8–12dp** (spec ≤8dp); section header **24dp above / 8dp below**; screen sections **24–32dp**; edge margin **16dp** phone, **24–32dp** tablet.
- A group's internal gap must be **at least 2× smaller** (ideally 3×) than the gap to the next group, or grouping inverts.
- Fix the usual mistakes: uniform 16dp everywhere, double padding (screen + card + content), inner padding smaller than outer gaps, eyeballed 13/17/18dp values, and a missing bottom inset that hides the last row under the navigation bar. Use `LazyColumn(contentPadding = …)`, not outer padding.

### 5. Borders

- Cards: **1dp `outlineVariant`** on `surface` (outlined card) *or* `surfaceContainerLow` with no border (elevated/filled look). Never both plus a shadow ([md3.io Card](https://md3.io/docs/components/card)).
- Inputs: 1dp `outline` unfocused, 2dp `primary` focused. The boundary must hit **3:1**; `#767676` on white passes, a pale decorative grey fails ([Adam Arant](https://adamarant.com/en/blog/border-vs-shadow-in-ui-when-each-wins-and-when-a-fill-does)).
- Dividers: 1dp `outlineVariant`, inset to the text keyline (the sources conflict between 16/24 and 72/16 insets; use the keyline arithmetic that matches your leading element).
- A selected row may gain a **2dp accent border** as a state cue; that is the one legitimate border-plus-surface case ([Marcus Andrey](https://marcusandrey.com/study/visual-design/corners-borders-and-shadows-with-a-rule.html)).
- Borders are the only cue that survives forced-colors and high-contrast modes; keep them on anything that must remain bounded.

### 6. Elevation and shadows

| Level | dp | Components | Use in the app |
|-------|----|------------|----------------|
| 0 | 0 | Filled/outlined cards, list, navigation rail, tabs | All cards, all list rows, app bar at rest |
| 1 | 1 | Elevated card, modal bottom sheet, elevated button | Sheet only |
| 2 | 3 | Scrolled app bar, menu, navigation bar | Menus, scrolled header |
| 3 | 6 | FAB, dialog, date/time picker, search | FAB and dialogs only |
| 4–5 | 8/12 | Hover, drag | Drag states only |

- **6dp is the maximum resting shadow** on mobile; 8dp and 12dp are interaction states ([M3 Elevation tokens](https://m3.material.io/styles/elevation/tokens)).
- Shadow only for surfaces that overlap the page and can be dismissed: FAB, dialog, sheet, menu, dragged card. No shadow on list cards, the navigation bar or a resting app bar.
- Dark mode: `shadowElevation = 0.dp`; express the layer with a lighter container.
- Compose pitfalls: `Modifier.shadow` clips content by default when elevation > 0 (`clip = false` to keep it); the parent clips the shadow (leave ≥8dp padding); shadow does not change draw order (use `zIndex`); every shadow allocates a graphics layer, so fifty shadowed cards are fifty layers ([Shadow modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/draw/shadow.modifier), [Surface](https://developer.android.com/reference/kotlin/androidx/compose/material3/Surface.composable)).
- If you hand-roll a shadow, use two layers: a tight 1–2dp contact shadow plus a wide soft ambient one, with one light source for the whole app ([Fluent 2](https://fluent2.microsoft.design/elevation/)).

### 7. Motion

| Token | Duration | Use |
|-------|----------|-----|
| Short | 50–200 ms | Press, ripple, small state changes |
| Medium | 250–400 ms | Screen and container transitions |
| Long | 450–600 ms | Large spatial moves |
| Extra long | 700–1000 ms | Rare, cinematic only |

- Standard easing `cubic-bezier(0.2, 0, 0, 1)`; decelerate `(0, 0, 0, 1)` for entering, accelerate `(0.3, 0, 1, 1)` for exiting ([Material motion tokens](https://tokencatalog.dev/md3/styles/motion/overview/sets/md.sys.motion)).
- Give pressed feedback in **under 100 ms**; 150–300 ms covers most micro-interactions ([NN/g](https://www.nngroup.com/articles/response-times-3-important-limits/)).
- Enable predictive back and test the system gesture ([Predictive back](https://developer.android.com/design/ui/mobile/guides/patterns/predictive-back)); use shared-element transitions for list → detail ([Shared elements](https://developer.android.com/develop/ui/compose/animation/shared-elements/navigation)); use springs for drag and dismiss, easing tokens for one-shot transitions.
- Motion exists to explain what changed. Honour the system "remove animations" setting.

### 8. Dark mode

- Use at least **three surface tones** (base, elevated card, overlay/menu) so layers stay legible; `#121212`/`#1E1E1E`-class bases, never `#000000` ([Monk Creatives](https://monkcreatives.com/a-practical-dark-mode-design-playbook-for-fintech-startups), [M2 Dark Theme](https://m2.material.io/design/color/dark-theme.html)).
- Target **7:1 for primary body text** in a money context and ≥4.5:1 for labels and amounts ([Monk Creatives](https://monkcreatives.com/a-practical-dark-mode-design-playbook-for-fintech-startups)).
- Prefer off-white text (`#E6E1E5` on `#1C1B1F`) over pure white on pure black, which halates and hides surface differentiation ([CHI 2022](https://dl.acm.org/doi/fullHtml/10.1145/3544548.3581552)).
- Desaturate brand colours and retune red/green for the dark background; check with a colour-vision simulator ([Wandr](https://www.wandr.studio/blog/dark-mode-fintech-dashboard-design)).
- Test both themes with dynamic colour on and off, at 200% font scale, with a 10-digit amount on screen.
