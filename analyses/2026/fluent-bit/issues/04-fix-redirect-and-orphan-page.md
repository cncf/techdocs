---
title: 'Fix the metrics_selector redirect and the page missing from SUMMARY.md'
labels: [bug]
repo: https://github.com/fluent/fluent-bit-docs/issues
---

<!-- cSpell:ignore metrics_selector -->

## Description

- `.gitbook.yaml` redirects `processor/metrics_selector` to
  `./pipeline/processors/metrics_selector.md`, but the file is
  `metrics-selector.md`.
  `https://docs.fluentbit.io/manual/processor/metrics_selector` returns 404, so
  old links to the page are broken.
- `administration/configuring-fluent-bit/files-schema-structure.md` isn't listed
  in `SUMMARY.md`, so readers can't reach it from the navigation.

## Completion criteria

The old URL redirects to the Metrics selector page, and the orphan page is in
`SUMMARY.md` or removed.

## Related material

This issue tracks recommended changes resulting from an analysis of the Fluent
Bit documentation commissioned by CNCF. The analysis and supporting documents
are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/fluent-bit`. See
[cncf/techdocs#482](https://github.com/cncf/techdocs/issues/482).

- [ ] To be filed in `fluent/fluent-bit-docs`
