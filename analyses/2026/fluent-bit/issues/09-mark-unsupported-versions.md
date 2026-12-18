---
title: 'Mark end-of-life and development docs versions'
labels: [enhancement]
repo: https://github.com/fluent/fluent-bit-docs/issues
---

## Description

The version selector offers versions back to 1.0. End-of-life versions (for
example 1.9 and 4.2, according to `SECURITY.md` in `fluent/fluent-bit`) have no
banner that marks them as unsupported. These versions and the `dev-5.2` variant,
which documents unreleased features from `master`, are indexed by search engines
with self-referencing canonical URLs, so search results can lead readers to
outdated or unreleased instructions.

## Completion criteria

- End-of-life versions show a banner that links to the current version.
- `dev-5.2` and end-of-life versions are `noindex`, or set their canonical URL
  to the current version.
- Optionally, `llms.txt` lists only supported versions.

## Related material

This issue tracks recommended changes resulting from an analysis of the Fluent
Bit documentation commissioned by CNCF. The analysis and supporting documents
are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/fluent-bit`. See
[cncf/techdocs#482](https://github.com/cncf/techdocs/issues/482).

- [ ] To be filed in `fluent/fluent-bit-docs`
