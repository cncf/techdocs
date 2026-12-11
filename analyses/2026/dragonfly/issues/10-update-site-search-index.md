---
title: Re-crawl the site search index for the current docs versions
labels: [bug]
repo: https://github.com/dragonflyoss/d7y.io/issues
cSpell:ignore: dragonflyoss dfdaemon
---

## Description

The Algolia DocSearch index behind the site search (`appId: 50KU9JDRGZ`, index
`d7y.io`) does not cover the current documentation. On 2026-12-10 it held docs
records for versions v2.0.2 through v2.1.0 and 29 records for `next`, and none
for v2.1.x through v2.5.0. Search is contextual, so on the homepage and the
latest docs (v2.5.0, tag `docs-default-v2.5.0`) a query such as "scheduler" or
"dfdaemon" returns no results, and single letters return only video session
pages. Re-crawl the index so it covers the current versions, and check the
crawler configuration so each new docs version is indexed when it is released.

## Completion criteria

A search for "scheduler" from the homepage and from `https://d7y.io/docs/`
returns pages from the latest docs version.

## Related material

This issue tracks recommended changes resulting from an analysis of the
Dragonfly documentation commissioned by CNCF. The analysis and supporting
documents are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/dragonfly`. See
[cncf/techdocs#335](https://github.com/cncf/techdocs/issues/335).

- [ ] To be filed in `dragonflyoss/d7y.io`
