---
title: 'Fix accessibility defects found by an automated scan'
labels: [bug, good first issue]
repo: https://github.com/fluent/fluent-bit-website/issues
---

<!-- cSpell:ignore cloun webuiprovider -->

## Description

An axe-core 4.14.1 scan (WCAG 2.0 and 2.1 A and AA) of the homepage, Community,
and How it works pages found one violation on each page, from a shared template:

- `meta-viewport`: `maximum-scale=1` in `layouts/partials/head.html` stops users
  from zooming.

Inspection of the homepage found:

- The CNCF logo (`/images/cloun-native.svg`) has an empty `alt` attribute.
- The GitHub star button's `aria-label` is "Star webuiprovider/fluent on
  GitHub".
- How it works has no `h1`.
- The visible footer Slack and X links both have `aria-label="social link"`, so
  screen readers can't tell them apart.

The scan ran on static HTML, so it didn't check color contrast or keyboard
navigation.

## Completion criteria

- The defects listed above are fixed.
- A scan in a browser (for example Lighthouse or axe DevTools) of the same
  pages, including color contrast and a keyboard-only check, finds no further
  violations, or follow-up issues are filed for those it finds.

## Related material

This issue tracks recommended changes resulting from an analysis of the Fluent
Bit documentation commissioned by CNCF. The analysis and supporting documents
are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/fluent-bit`. See
[cncf/techdocs#482](https://github.com/cncf/techdocs/issues/482).

- [ ] To be filed in `fluent/fluent-bit-website`
