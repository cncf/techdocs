---
title: 'Add a glossary, a FAQ, and where to get help'
labels: [enhancement]
repo: https://github.com/fluent/fluent-bit-docs/issues
---

<!-- cSpell:ignore centos opensearch -->

## Description

- There is no glossary. "Key concepts" defines some terms, but terms such as
  chunk, task, coroutine, and processor are defined only where they're used.
- There is no FAQ page. Four pages have their own FAQ section:
  `installation/downloads/docker.md`,
  `installation/downloads/linux/redhat-centos.md`,
  `installation/downloads/windows.md`, and `pipeline/outputs/opensearch.md`.
- No page tells readers where to ask a question or report a problem. The
  Troubleshooting page explains diagnostic tools but doesn't mention Slack,
  GitHub issues, or GitHub Discussions.

## Completion criteria

- A glossary page is in the navigation and linked from "Key concepts".
- A FAQ page is linked from Troubleshooting. It consolidates or links to the
  four page-level FAQ sections.
- Troubleshooting and the docs landing page have a "Get help" section that names
  Slack, GitHub issues, and GitHub Discussions.

## Related material

This issue tracks recommended changes resulting from an analysis of the Fluent
Bit documentation commissioned by CNCF. The analysis and supporting documents
are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/fluent-bit`. See
[cncf/techdocs#482](https://github.com/cncf/techdocs/issues/482).

- [ ] To be filed in `fluent/fluent-bit-docs`
