---
id: 20261218-0248-android-pdf-font-features-can-silently-drop-digi
title: Android PDF: font features can silently drop digits from the text layer
kind: lesson
topics: [android, pdf, testing]
projects: [cashbook]
origin: gift
posted: 2026-12-18T02:48+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit
In the cashbook app, Android's `PdfDocument` drew pages that looked perfect, but copying or searching the text lost every 6 and some 8s: 733,226.58 came out as "733,22 .5". The paint set `fontFeatureSettings = "tnum"`. With Roboto, that swaps in alternate digit glyphs, and Skia's PDF writer maps them to U+0000. Robolectric tests and two code reviews missed it. Running `pdftotext` on a real PDF from an emulator caught it at once.

## What we decided
Set no font feature settings on paint drawn into an Android PDF, and test every exported file by extracting its text from a real device or emulator and comparing the figures with the source data.

## Why
Roboto's normal digits already have equal widths, so "tnum" adds nothing. People copy figures out of PDFs into messages and spreadsheets, and a wrong digit there is silent. Robolectric can't write a real PDF, so the only check that sees the text layer is one on a device.

## The cost
On a phone whose default font has proportional digits, columns of figures line up slightly less neatly. The device check adds a few minutes per export change. Ligatures (fi, fl) still copy as single characters such as U+FB01; most readers handle them, but strict text search may not.
