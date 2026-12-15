---
title: 'Add trademark guidelines to the website footer and move the CNCF logo'
labels: [bug]
repo: https://github.com/fluent/fluent-bit-website/issues
---

## Description

Checked against the
[CNCF website guidelines checklist](https://github.com/cncf/techdocs/blob/main/docs/website-guidelines-checklist.md):

- The visible footer on every page of https://fluentbit.io has no trademark
  guidelines. Item 7 says website footers must include them (**must**).
- The CNCF logo is in the middle of the homepage, in the fourth of six content
  sections. Item 6 asks for it near the bottom of the project homepage.

The footer copyright notice, "© 2015-2025 The Fluent Bit Authors", already meets
item 5.

As a cleanup, not a requirement: the navigation (`layouts/partials/header.html`)
also shows "© 2021 Fluent Bit. All rights reserved", which doesn't name the
project authors and disagrees with the footer notice.

`layouts/partials/footer.html` also contains markup that is never displayed,
because it is inside `d-none` containers: 16 links to `#` (from
`data/footer.yml` and `params.footer.bottom` in `config.toml`), a "Stay Updated"
email form with no `action`, and icon-only social links. Readers can't see it,
but it misleads people editing the template and tools that ignore CSS.

## Completion criteria

- The footer includes the trademark guidelines, either as a link to
  [Trademark Usage](https://www.linuxfoundation.org/trademark-usage/) (directly
  or through a "Terms of service" page) or as the text "The Linux Foundation®
  (TLF) has registered trademarks and uses trademarks. For a list of TLF
  trademarks, see Trademark Usage."
- The CNCF logo is near the bottom of the homepage. (Its missing `alt` text is
  tracked in the accessibility issue.)
- Optional cleanup: the navigation copyright notice is removed. If it stays, it
  names the project authors, preferably in the year-less form that the CNCF
  [copyright notice guidance](https://github.com/cncf/foundation/blob/main/copyright-notices.md)
  recommends ("Copyright The Fluent Bit Authors.").
- Optional cleanup: the hidden `d-none` footer markup is removed.

## Related material

This issue tracks recommended changes resulting from an analysis of the Fluent
Bit documentation commissioned by CNCF. The analysis and supporting documents
are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/fluent-bit`. See
[cncf/techdocs#482](https://github.com/cncf/techdocs/issues/482).

- [ ] To be filed in `fluent/fluent-bit-website`
