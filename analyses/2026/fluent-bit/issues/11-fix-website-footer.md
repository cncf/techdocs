---
title: 'Fix the website footer and copyright notices'
labels: [bug]
repo: https://github.com/fluent/fluent-bit-website/issues
---

## Description

The visible footer on every page of https://fluentbit.io:

- has a stale copyright year ("© 2015-2025 The Fluent Bit Authors")
- has no Linux Foundation trademark notice, which is a CNCF requirement
  (**must**)
- has no "Terms & Conditions" or "Privacy Policy" link
- has no CNCF logo

The navigation (`layouts/partials/header.html`) also shows "© 2021 Fluent Bit.
All rights reserved", which doesn't name the project authors and conflicts with
the footer notice.

`layouts/partials/footer.html` also contains markup that is never displayed,
because it is inside `d-none` containers: 16 links to `#` (from
`data/footer.yml` and `params.footer.bottom` in `config.toml`), a "Stay Updated"
email form with no `action`, and icon-only social links. Readers can't see it,
but it misleads people editing the template and tools that ignore CSS.

## Completion criteria

- The footer has the trademark text "The Linux Foundation® (TLF) has registered
  trademarks and uses trademarks." with a link to
  [Trademark Usage](https://www.linuxfoundation.org/trademark-usage/).
- The copyright year is generated at build time.
- The navigation copyright notice is removed or matches the footer.
- The footer has visible "Terms & Conditions" and "Privacy Policy" links to the
  Linux Foundation policies.
- The CNCF logo is in the footer with `alt` text.
- Optional cleanup: the hidden `d-none` footer markup is removed.

## Related material

This issue tracks recommended changes resulting from an analysis of the Fluent
Bit documentation commissioned by CNCF. The analysis and supporting documents
are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/fluent-bit`. See
[cncf/techdocs#482](https://github.com/cncf/techdocs/issues/482).

- [ ] To be filed in `fluent/fluent-bit-website`
