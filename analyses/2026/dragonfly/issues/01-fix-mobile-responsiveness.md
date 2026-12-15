---
title: Fix mobile responsiveness
labels: [bug]
repo: https://github.com/dragonflyoss/d7y.io/issues
cSpell:ignore: dragonflyoss
---

## Description

Reproduce and fix the layout problems reported in
[dragonflyoss/d7y.io#427](https://github.com/dragonflyoss/d7y.io/issues/427) at
common breakpoints (360px, 768px, 1024px); the issue includes Safari and Chrome
screenshots as a starting point. Use browser dev tools to identify the offending
CSS/theme customizations in `src/css/custom.css` or theme overrides, and fix or
adjust them. iPhone testing for this analysis found horizontal scrolling on the
homepage only; the other pages flowed correctly, so start with the homepage
sections. Note that `#427` was filed by an external contributor and has had no
maintainer comment in over five months; it needs reproduction and a decision,
not just a re-priority nudge.

## Completion criteria

The top-nav, sidebar, in-page TOC, and Algolia search modal are all usable at
360px, 768px, and 1024px widths.

## Related material

This issue tracks recommended changes resulting from an analysis of the
Dragonfly documentation commissioned by CNCF. The analysis and supporting
documents are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/dragonfly`. See
[cncf/techdocs#335](https://github.com/cncf/techdocs/issues/335).

- [x] `https://github.com/dragonflyoss/d7y.io/issues/427` (already filed;
      unattended since 2026-06-17)
