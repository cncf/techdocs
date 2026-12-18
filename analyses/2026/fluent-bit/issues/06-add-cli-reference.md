---
title: 'Add a complete command-line reference'
labels: [enhancement]
repo: https://github.com/fluent/fluent-bit-docs/issues
---

## Description

The
[Command line interface](https://docs.fluentbit.io/manual/administration/configuring-fluent-bit#command-line-interface)
section tells readers to run `fluent-bit --help` and documents only `--dry-run`,
`--generate-config`, and `--enable-fips`. Readers who can't run the binary, or
who are comparing versions, have no reference for the other flags.

## Completion criteria

A reference page lists every flag in `fluent-bit --help` for the current
release, with a description and an example where useful. The release process, or
a script in the repository, regenerates the list.

## Related material

This issue tracks recommended changes resulting from an analysis of the Fluent
Bit documentation commissioned by CNCF. The analysis and supporting documents
are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/fluent-bit`. See
[cncf/techdocs#482](https://github.com/cncf/techdocs/issues/482).

- [ ] To be filed in `fluent/fluent-bit-docs`
