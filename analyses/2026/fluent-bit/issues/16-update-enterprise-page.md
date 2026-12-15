---
title: 'Update the Enterprise page listing'
labels: [enhancement]
repo: https://github.com/fluent/fluent-bit-website/issues
---

## Description

The [Enterprise](https://fluentbit.io/enterprise/) page:

- lists companies in a fixed order (Telemetry Forge, Chronosphere, ClearCode)
  that is neither alphabetical nor randomized
- tells companies to "open a pull request in the primary Fluent Bit GitHub
  repository", but the list is in this repository (`content/enterprise.md`)
- links Chronosphere to its general sales contact form with
  `utm_source=fluent-bit` tracking, rather than to a page about its Fluent Bit
  support

CNCF guidelines ask that support listings be alphabetized or randomized, link to
pages about support for the project, and not capture sales leads.

## Completion criteria

- The list is alphabetized or randomized on load.
- The instruction points to this repository and states the criteria for being
  listed.
- Each company links to a page that describes its Fluent Bit support.

## Related material

This issue tracks recommended changes resulting from an analysis of the Fluent
Bit documentation commissioned by CNCF. The analysis and supporting documents
are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/fluent-bit`. See
[cncf/techdocs#482](https://github.com/cncf/techdocs/issues/482).

- [ ] To be filed in `fluent/fluent-bit-website`
