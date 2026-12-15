---
title:
  'Fix the website footer: legal notices, placeholder links, and email form'
labels: [bug]
repo: https://github.com/fluent/fluent-bit-website/issues
---

## Description

The footer on every page of https://fluentbit.io:

- has a stale copyright year ("© 2015-2025 The Fluent Bit Authors")
- has no Linux Foundation trademark notice, which is a CNCF requirement
  (**must**)
- has 16 links that point to `#`, including "Terms & Conditions", "Privacy
  Policy", "Contributing", and "Why Fluentd?"
- has a "Stay Updated" email form with no `action`, so submitted addresses go
  nowhere
- has no CNCF logo

The links are in `data/footer.yml` and `layouts/partials/footer.html`.

## Completion criteria

- The footer has the trademark text "The Linux Foundation® (TLF) has registered
  trademarks and uses trademarks." with a link to
  [Trademark Usage](https://www.linuxfoundation.org/trademark-usage/).
- The copyright year is generated at build time.
- "Terms & Conditions" and "Privacy Policy" link to the Linux Foundation
  policies; every other link has a real target or is removed.
- The email form works or is removed.
- The CNCF logo is in the footer with `alt` text.

## Related material

This issue tracks recommended changes resulting from an analysis of the Fluent
Bit documentation commissioned by CNCF. The analysis and supporting documents
are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/fluent-bit`. See
[cncf/techdocs#482](https://github.com/cncf/techdocs/issues/482).

- [ ] To be filed in `fluent/fluent-bit-website`
