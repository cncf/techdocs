---
title: 'Document the version branches, backports, and PR previews'
labels: [enhancement]
repo: https://github.com/fluent/fluent-bit-docs/issues
---

## Description

`CONTRIBUTING.md` says that merged changes appear on the docs site "within a few
minutes". Changes merged to `master` appear only in the `dev-5.2` variant. They
reach the default `5.2` variant through backport PRs (for example
[#2873](https://github.com/fluent/fluent-bit-docs/pull/2873)), and the backport
process isn't described. Contributors can't tell whether their change will reach
readers of the current release.

`CONTRIBUTING.md` also says that GitBook has no local preview and that a
maintainer checks rendering. It doesn't mention the public GitBook preview that
each PR gets through the GitBook status check.

## Completion criteria

`CONTRIBUTING.md` explains:

- which branch feeds which GitBook variant
- when a change must be backported, and who makes the backport PR
- how to open the GitBook preview for a PR

## Related material

This issue tracks recommended changes resulting from an analysis of the Fluent
Bit documentation commissioned by CNCF. The analysis and supporting documents
are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/fluent-bit`. See
[cncf/techdocs#482](https://github.com/cncf/techdocs/issues/482).

- [ ] To be filed in `fluent/fluent-bit-docs`
