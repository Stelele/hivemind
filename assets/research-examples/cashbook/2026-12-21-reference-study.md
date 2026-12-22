# Reference study: Khata Cash Book (21 Dec 2026)

What a professional cashbook does, studied on the SM-M366B with
`cashbooknew.digital.khata.cashbook.daily.solution` v2.0.1.1 ("Cash Book").
Captured stills and transition frames are in `/tmp/ref/` (not committed: they show a real book).
Purpose: learn its workflow, interactivity and feel, then rebuild ours to match.

## Screen graph (from the APK manifest)

Classic multi-activity app, ~40 activities. The core loop:

    OnlyBook_Activity (ledger)
      -> AddEntryActivity          (+ Income / − Expense)
      -> EntryViewActivity         (one record: edit/delete/duplicate/bookmark/share)
      -> SearchEntry_Activity
      -> FilterOptionActivity      (sliders icon)
      -> BookSummaryActivity
      -> CashCalculatorActivity / CashDenominationActivity
      -> CategoryListActivity / AddCategoryActivity / PaymentModeListActivity
      -> CreateReportActivity -> PdfPreiveActivity / ReportViewerActivity
      -> CalendarViewActivity, Note/Reminder screens, BudgetPlanner, SpendingChart
      -> Setting_Activity (+ many sub-settings: currency symbol, number format,
         entry fields, default view, app lock, language)
    Drawer: Books, Insights, Budget, Summary, Create Report, Export All Books,
            Saved Reports, Bookmark, Notebook, Note Counter, Backup & Restore,
            Settings, Contact Us (+ "Upgrade to PRO" pill)

## Ledger home (OnlyBook_Activity)

- App bar: ☰ menu, book name + red sync dot + ⌄ chevron (opens the Books sheet),
  search, blue calendar tile ("21"), PDF export, ⋮ overflow.
- Filter row: pill chips All (filled indigo) / Income / Expense (outlined) + sliders icon.
- Ad-free upsell strip with a "Try now" outlined pill.
- Date-grouped list: full-bleed darker date bands ("Sun, Oct 18"), then rows:
  title + category (with emoji-ish icon), "Cash", right side: signed amount
  (red expense / green income) over a white running balance. Hairline dividers.
- Pinned bottom: two big pill buttons "+ Income" (green #10B981) and
  "− Expense" (red #EF4444), then a 3-column summary card
  (Income green / Expenses red / Total) with vertical dividers.
- No FAB, no bottom navigation; the drawer carries global navigation.
- Palette: page #111821, bands #090E14, hairlines #1F2733, accent indigo #4863D4,
  green #10B981, red #EF4444, secondary text #9CA3AF.
- Typography: one sans; hierarchy by size and colour, not many weights.

## Add Entry (AddEntryActivity)

- Header: back arrow, title "Income"/"Expense", bookmark icon, ⋮ menu.
- Income / Expense segmented pills (Income green-filled when selected).
- Date chip with calendar icon + ‹ › and a time chip with clock icon.
- Amount (with calculator icon), Name (with mic), Category (tag icon), Remark.
- Payment Mode row of quick chips: Cash / Cheque / Debit Card / Add.
- Two actions: outlined "Continue" and filled "Save".

## Record details (EntryViewActivity)

- App bar: back, "Record details", duplicate icon, bookmark toggle, share.
- One rounded card: title + coloured amount, then rows Category / Payment Mode /
  Date & Time; "Last edited : ..." centred below.
- Two outlined buttons: Edit (periwinkle/pencil) and Delete (red/trash).
- Amount colour encodes direction (red expense, green income).

## Search (SearchEntry_Activity)

- Back arrow + inline borderless field ("Search by amount, remark, name").
- Horizontally scrollable filter chips with chevrons: Period / Records / Category.
- Totals card: Income green / Expenses red / Total, three columns.
- "Showing 324 records" between hairlines, then date-grouped results (same rows
  as the ledger). Live filtering as you type. No recent searches.

## Filters (FilterOptionActivity)

- Full-screen list of full-width cards, one per filter dimension:
  Date, Records Type (highlighted), Payment Mode, Name, Category, Attachment.
- Each card: icon, title, subtitle summarising the current value ("All").
- Blue "Apply" button pinned at the bottom. Tapping a card opens a value picker.

## Books sheet (book switcher)

- Modal bottom sheet from the chevron: "Books" title + X close.
- Org row, then one row per book (icon, name, last-changed subtitle);
  the selected book gets a filled blue check at the right.
- Outlined "Edit" + filled "Add Book" at the bottom.

## Category sheet

- Modal bottom sheet from the Category field: "Select Category" + X.
- Two-column grid of category cards with emoji icons; one tap selects and closes.
- Outlined "Reorder" + filled "Add New". No search field (their list is short).

## Drawer

- ~68% width, dark panel, "Cash Book" wordmark, PRO upsell pill, then a flat
  13-item icon+label list (no section headers, no footer).

## Motion (measured from screen recordings, 10 fps)

- Bottom sheets: slide UP from the bottom edge, ~200 ms, strong ease-out
  (displacement 195 -> 182 -> 13 px per 100 ms), scrim dims in during the same
  time, rounded top corners ~24 px, opaque sheet (not a fade).
- Navigation drawer: slides in from the left, ~300-400 ms, ease-out
  (frame diffs 15 -> 10 -> 7 -> 2).
- Activity changes (Add Entry): ~600 ms total, two phases (screen moves in,
  then content settles); closing ~300 ms. All decelerating, no overshoot.
- Everything ripples (Material press states) because the app is built on
  Android's Material widgets.

## The feel, in a sentence

Dark near-black surfaces, one indigo accent, green/red only for money,
fully-rounded pills for actions, a pinned bottom action bar, big
touch-friendly rows, grouped-by-date lists, and short decelerating slides
for every layer that appears.

## What we have copied so far (feat/pro-feel)

- Navigation slides in/out (shared-axis X, 300 ms, FastOutSlowIn) instead of a crossfade.
- Record details: Share in the app bar; Edit and Delete both outlined.
- The amount field's calculator: a keypad dialog (C ⌫ ÷ ×, digits, + − =) that
  works out the figure and fills it in (`workOut` is pure and tested).
- One-line button labels that shrink instead of wrapping.
- Full-bleed day bands on the ledger (rail colour behind the grouped rows).

Not copied yet (each changes our app's structure, so they are Gift's call):

- The totals card moved to the bottom of the ledger, above the action pills.
- A dedicated Search screen with filter chips and a totals card.
- Income/Expense segmented tabs inside one entry form (ours are separate routes).
- The book-switcher bottom sheet on phones (our Books home stands in for it).
