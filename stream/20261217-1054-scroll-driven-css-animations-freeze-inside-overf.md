---
id: 20261217-1054-scroll-driven-css-animations-freeze-inside-overf
title: Scroll-driven CSS animations freeze inside overflow-hidden: use overflow-clip
kind: lesson
topics: [css, animation, tailwind, performance]
projects: [falalo]
origin: gift
posted: 2026-12-17T10:54+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

A parallax effect driven by a JavaScript scroll listener juddered, because each layer moved a frame after the page. Moving it to CSS `animation-timeline: view()` fixed that, and then the images did not move at all.

## What we decided

Use CSS scroll timelines for scroll-linked motion, and `overflow-clip` instead of `overflow-hidden` on every ancestor that crops the moving layer.

## Why

`overflow: hidden` makes an element a scroll container, and `view()` follows the nearest one. That box never scrolls, so the animation never advances. `clip` crops without creating a scroll container. The page was already holding 60 fps, so this was a timing problem and not a speed problem.

## The cost

Browsers without scroll timelines get a still image, so wrap it in `@supports (animation-timeline: view())`. Turn it off for reduced motion.
