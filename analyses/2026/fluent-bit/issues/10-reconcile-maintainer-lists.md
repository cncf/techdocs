---
title: 'Reconcile MAINTAINERS.md files with fluent/.project'
labels: [enhancement]
repo: https://github.com/fluent/fluent-bit-docs/issues
---

<!-- cSpell:ignore paigerduty Pala Palo eschabell -->

## Description

`fluent/.project` `maintainers.yaml` is the source of truth for project
ownership and lists 11 members in the `fluent-bit-maintainers` team. The
repository files disagree with it:

- The docs repository `MAINTAINERS.md` lists 5 of the 11.
- The website repository `MAINTAINERS.md` lists 5 people, including
  `paigerduty`, who isn't in `maintainers.yaml`. It misspells "Palo Alto
  Networks" as "Pala Alto Networks" and keeps a "Documentation portion" column
  copied from the docs file.
- The code repository `MAINTAINERS.md` lists 10 of the 11; it omits `eschabell`.

Readers can't tell who maintains the docs and website.

## Completion criteria

The three `MAINTAINERS.md` files agree with `maintainers.yaml`, or state that
they list a subset of it and link to it.

## Related material

This issue tracks recommended changes resulting from an analysis of the Fluent
Bit documentation commissioned by CNCF. The analysis and supporting documents
are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/fluent-bit`. See
[cncf/techdocs#482](https://github.com/cncf/techdocs/issues/482).

- [ ] To be filed in `fluent/fluent-bit-docs`
