---
title: Surface "how to contribute to these docs" from the live site
labels: [good first issue, documentation]
repo: https://github.com/dragonflyoss/d7y.io/issues
cSpell:ignore: dragonflyoss
---

## Description

Link the docs repo's `README.md` "Add or Update Docs" section from the published
site (footer or sidebar), rather than relying only on per-page "Edit this page"
links. While there, fix two rough edges in that section: it says "these five
files" but lists three (`docs/`, `docs/resource/`, `sidebars/docs.js`), and its
image example uses `./resources/` while the actual directory is `docs/resource/`
(singular).

## Completion criteria

A reader of the live docs site can find contribution instructions from a footer
or sidebar link, without first finding the GitHub repository on their own, and
the README's file-count and image-path wording are accurate.

## Related material

Related material in the current docs: `README.md`, the site footer/sidebar
configuration.

This issue tracks recommended changes resulting from an analysis of the
Dragonfly documentation commissioned by CNCF. The analysis and supporting
documents are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/dragonfly`. See
[cncf/techdocs#335](https://github.com/cncf/techdocs/issues/335).

- [ ] To be filed in `dragonflyoss/d7y.io`
