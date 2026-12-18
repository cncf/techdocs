---
title: 'Add a Getting started page'
labels: [enhancement]
repo: https://github.com/fluent/fluent-bit-docs/issues
---

## Description

The docs have no "Getting started" or quickstart page. The website's "Get
started" button goes to "Download and install Fluent Bit", which lists
platforms. To run a first pipeline, a new user must combine an installation
page, "Configure Fluent Bit", and plugin pages, and no installation page says
what to read next.

Add a "Getting started" page, in the navigation between Concepts and
Installation, that:

1. Installs Fluent Bit with a package or runs the container image.
2. Runs a minimal pipeline, such as the `dummy` input to the `stdout` output,
   with a YAML configuration.
3. Shows the expected output so that the reader can confirm it works.
4. Links to "Configure Fluent Bit", "Key concepts", and the Data pipeline
   section as next steps.

## Completion criteria

The page is published in the current version and linked from the docs landing
page, and the website's "Get started" button points to it.

## Related material

This issue tracks recommended changes resulting from an analysis of the Fluent
Bit documentation commissioned by CNCF. The analysis and supporting documents
are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/fluent-bit`. See
[cncf/techdocs#482](https://github.com/cncf/techdocs/issues/482).

- [ ] To be filed in `fluent/fluent-bit-docs`
