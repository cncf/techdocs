---
title: Run and record an accessibility audit
labels: [documentation]
repo: https://github.com/dragonflyoss/d7y.io/issues
cSpell:ignore: dragonflyoss linkedin
---

## Description

Run an automated accessibility scanner (for example, axe DevTools or Lighthouse
accessibility audit) against the home page, Quick Start, Architecture, FAQ, and
one Reference page. Also do a manual keyboard-only navigation check on the same
pages. Fix the following defects already found by direct inspection (no scanner
run needed to confirm these):

- Footer social icons have mismatched `alt` text: the Twitter icon's `alt` reads
  "youtube icon" and the Slack icon's `alt` reads "linkedin icon"
  (`docusaurus.config.js`).
- The homepage has 53 `<img>` elements, 41 without `alt` text, 6 of those with
  the uninformative `alt="button logo"`.
- The homepage has 8 `<h1>` elements (should be one per page); individual docs
  pages are cleaner (one `<h1>`).
- The Docusaurus color-mode switch is disabled (`disableSwitch: true` in
  `docusaurus.config.js`).

## Completion criteria

The defects listed above are fixed. Additional findings from the scanner pass
(color contrast, heading order, keyboard-only navigation) are recorded as a
short report, and follow-up issues are filed in `dragonflyoss/d7y.io` for
anything else found.

## Related material

This issue tracks recommended changes resulting from an analysis of the
Dragonfly documentation commissioned by CNCF. The analysis and supporting
documents are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/dragonfly`. See
[cncf/techdocs#335](https://github.com/cncf/techdocs/issues/335).

- [ ] To be filed in `dragonflyoss/d7y.io`
