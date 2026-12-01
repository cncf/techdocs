---
title: Confirm analytics/indexing scoping for non-production deploys
labels: [bug]
repo: https://github.com/dragonflyoss/d7y.io/issues
cSpell:ignore: dragonflyoss
---

## Description

Verify that Netlify deploy-preview and non-default-branch builds do not report
to the production GA4 property and are excluded from search-engine indexing (for
example, via `noindex` headers or `robots.txt` on preview deploys).

## Completion criteria

Preview/branch deploys are confirmed excluded from production analytics and
search-engine indexing, or fixed if they are not.

## Related material

This issue tracks recommended changes resulting from an analysis of the
Dragonfly documentation commissioned by CNCF. The analysis and supporting
documents are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/dragonfly`. See
[cncf/techdocs#335](https://github.com/cncf/techdocs/issues/335).

- [ ] To be filed in `dragonflyoss/d7y.io`
