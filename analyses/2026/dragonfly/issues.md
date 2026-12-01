---
title: Dragonfly Umbrella Issue and Issues List
tags: [Dragonfly]
cSpell:ignore: dragonflyoss dfget
---

## Overview

This issue tracks recommended changes resulting from an analysis of the
Dragonfly documentation commissioned by CNCF. The analysis and supporting
documents are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/dragonfly`.

The CNCF Dragonfly documentation effort is tracked in the CNCF Tech Docs repo:
https://github.com/cncf/techdocs/issues

This is an **AI-drafted** backlog, pending review by a CNCF technical writer
(see [cncf/techdocs#335](https://github.com/cncf/techdocs/issues/335)) and by
Dragonfly maintainers before any issue below is opened in `dragonflyoss/d7y.io`.

## Umbrella issue

To be created in `dragonflyoss/d7y.io` once this analysis is reviewed and
accepted by the Dragonfly maintainers. Link each sub-issue below to it with a
Markdown checkbox once filed.

## Issues

Each issue below is its own file under [`issues/`](.), grouped by the high-level
actions in [implementation.md](implementation.md) and formatted the way
[cncf/techdocs#385](https://github.com/cncf/techdocs/pull/385) formatted the
KubeVirt issues backlog: YAML front matter with `title`, `labels`, and the
destination `repo`, followed by the issue body. Labels listed below are
confirmed to already exist in `dragonflyoss/d7y.io`.

<!-- markdownlint-disable line-length -->

| File                                                                                                 | Title                                                         | Labels                              | Already filed                                             |
| ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- | ----------------------------------- | --------------------------------------------------------- |
| [`issues/01-fix-mobile-responsiveness.md`](issues/01-fix-mobile-responsiveness.md)                   | Fix mobile responsiveness                                     | `bug`                               | [#427](https://github.com/dragonflyoss/d7y.io/issues/427) |
| [`issues/02-run-accessibility-audit.md`](issues/02-run-accessibility-audit.md)                       | Run and record an accessibility audit                         | `documentation`                     | -                                                         |
| [`issues/03-add-persona-section.md`](issues/03-add-persona-section.md)                               | Add a persona / "who is this for" section                     | `documentation`                     | -                                                         |
| [`issues/04-expand-faq-troubleshooting.md`](issues/04-expand-faq-troubleshooting.md)                 | Expand the FAQ into a troubleshooting reference               | `documentation`                     | -                                                         |
| [`issues/05-add-first-download-tutorial.md`](issues/05-add-first-download-tutorial.md)               | Add a single happy-path "first download" tutorial             | `documentation`                     | -                                                         |
| [`issues/06-document-injector-configuration.md`](issues/06-document-injector-configuration.md)       | Review and merge the injector configuration docs PR           | `documentation`                     | [#481](https://github.com/dragonflyoss/d7y.io/pull/481)   |
| [`issues/07-document-namespace-level-injection.md`](issues/07-document-namespace-level-injection.md) | Review and merge the namespace-level injection docs PR        | `documentation`                     | [#428](https://github.com/dragonflyoss/d7y.io/pull/428)   |
| [`issues/08-document-dfget-digest-option.md`](issues/08-document-dfget-digest-option.md)             | Review and merge the `dfget` digest option docs PR            | `documentation`                     | [#359](https://github.com/dragonflyoss/d7y.io/pull/359)   |
| [`issues/09-triage-label-existing-issues.md`](issues/09-triage-label-existing-issues.md)             | Triage and label existing docs-repo issues                    | `good first issue`, `help wanted`   | -                                                         |
| [`issues/10-surface-contributing-docs-link.md`](issues/10-surface-contributing-docs-link.md)         | Surface "how to contribute to these docs" from the live site  | `good first issue`, `documentation` | -                                                         |
| [`issues/11-publish-llms-txt.md`](issues/11-publish-llms-txt.md)                                     | Publish `llms.txt` and Markdown-equivalent pages              | `enhancement`                       | -                                                         |
| [`issues/12-add-community-page.md`](issues/12-add-community-page.md)                                 | Add a lightweight Community page to the site                  | `good first issue`, `documentation` | -                                                         |
| [`issues/13-confirm-analytics-indexing-scoping.md`](issues/13-confirm-analytics-indexing-scoping.md) | Confirm analytics/indexing scoping for non-production deploys | `bug`                               | -                                                         |

<!-- markdownlint-enable line-length -->
