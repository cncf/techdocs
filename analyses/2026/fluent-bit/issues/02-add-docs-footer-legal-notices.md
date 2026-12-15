---
title: 'Add copyright and trademark notices to the docs site footer'
labels: [enhancement]
repo: https://github.com/fluent/fluent-bit-docs/issues
---

## Description

The footer of https://docs.fluentbit.io/manual has no copyright notice and no
trademark guidelines. The
[CNCF website guidelines checklist](https://github.com/cncf/techdocs/blob/main/docs/website-guidelines-checklist.md)
asks for a copyright notice at the bottom of the page that names the project
authors or CNCF (item 5), and says website footers must include trademark
guidelines (item 7). This is a **must** fix.

GitBook site customization allows a custom footer. Add:

- a copyright notice that names the project authors. The CNCF
  [copyright notice guidance](https://github.com/cncf/foundation/blob/main/copyright-notices.md)
  recommends a form with no year, such as "Copyright The Fluent Bit Authors."
- the trademark guidelines, by either route that item 7 allows:
  - a link to
    [Trademark Usage](https://www.linuxfoundation.org/trademark-usage/),
    directly or through a "Terms of service" page, or
  - the text "The Linux Foundation® (TLF) has registered trademarks and uses
    trademarks. For a list of TLF trademarks, see
    [Trademark Usage](https://www.linuxfoundation.org/trademark-usage/)."

## Completion criteria

Every page of the docs site, in every version, shows in the footer:

- a copyright notice that names the project authors or CNCF
- the trademark guidelines, either as a link to Trademark Usage (directly or
  through a "Terms of service" page) or as the trademark text

## Related material

This issue tracks recommended changes resulting from an analysis of the Fluent
Bit documentation commissioned by CNCF. The analysis and supporting documents
are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/fluent-bit`. See
[cncf/techdocs#482](https://github.com/cncf/techdocs/issues/482).

- [ ] To be filed in `fluent/fluent-bit-docs`
