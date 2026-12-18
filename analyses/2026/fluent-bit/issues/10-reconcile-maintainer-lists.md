---
title: 'Confirm which Fluent Bit maintainer list is correct'
labels: [question]
repo: https://github.com/fluent/fluent-bit/issues
---

<!-- cSpell:ignore paigerduty Pala Palo eschabell -->

## Description

Four files list Fluent Bit maintainers, and they disagree:

- The `fluent-bit-maintainers` team in `fluent/.project` `maintainers.yaml` is
  annotated with "Source of truth:
  https://github.com/fluent/fluent-bit/blob/master/MAINTAINERS.md". That
  `MAINTAINERS.md` lists 10 people.
- `maintainers.yaml` lists 11: the same 10 and `eschabell`.
- The docs repository `MAINTAINERS.md` lists 5 of the 11.
- The website repository `MAINTAINERS.md` lists 5 people, including
  `paigerduty`, who is in neither the code repository file nor
  `maintainers.yaml`. It misspells "Palo Alto Networks" as "Pala Alto Networks"
  and keeps a "Documentation portion" column copied from the docs file.

Readers can't tell who maintains the docs and website. Questions for the
maintainers:

- Should `maintainers.yaml` match the code repository `MAINTAINERS.md`, and in
  which direction?
- Are the docs and website lists subsets of the project list, with their own
  scope?

## Completion criteria

- The maintainers have answered the questions above.
- `maintainers.yaml` and the code repository `MAINTAINERS.md` agree.
- The docs (`fluent/fluent-bit-docs`) and website (`fluent/fluent-bit-website`)
  `MAINTAINERS.md` files either match the project list or state that they list a
  subset and link to the code repository file. The website file's spelling and
  copied column are fixed.

## Related material

This issue tracks recommended changes resulting from an analysis of the Fluent
Bit documentation commissioned by CNCF. The analysis and supporting documents
are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/fluent-bit`. See
[cncf/techdocs#482](https://github.com/cncf/techdocs/issues/482).

- [ ] To be filed in `fluent/fluent-bit`
