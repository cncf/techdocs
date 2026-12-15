---
title: Fluent Bit Umbrella Issue and Issues List
tags: [Fluent Bit]
---

## Overview

This issue tracks recommended changes resulting from an analysis of the Fluent
Bit documentation commissioned by CNCF. The analysis and supporting documents
are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/fluent-bit`.

The CNCF Fluent Bit documentation effort is tracked in the CNCF Tech Docs repo:
https://github.com/cncf/techdocs/issues

This is an **AI-drafted** backlog, pending review by a CNCF technical writer
(see [cncf/techdocs#482](https://github.com/cncf/techdocs/issues/482)) and by
Fluent Bit maintainers before any issue below is opened.

## Umbrella issue

To be created in `fluent/fluent-bit-docs` once this analysis is reviewed and
accepted by the Fluent Bit maintainers. Link each sub-issue below to it with a
Markdown checkbox once filed.

## Issues

Each issue below is its own file under [`issues/`](.), grouped by the high-level
actions in [implementation.md](implementation.md). Each file has YAML front
matter with `title`, `labels`, and the destination `repo`, followed by the issue
body. Labels listed below already exist in the destination repository.
`fluent/fluent-bit-docs` has no `documentation` or `good first issue` label, so
its issues use `bug` or `enhancement`; creating those labels is listed as a
maintainer action in [implementation.md](implementation.md#maintainer-actions).

<!-- markdownlint-disable line-length -->

### fluent/fluent-bit-docs

| File                                                                                       | Title                                                                  | Labels        | Already filed |
| ------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------- | ------------- | ------------- |
| [`issues/01-add-docs-license.md`](issues/01-add-docs-license.md)                           | Add a license file for the documentation                               | `enhancement` | -             |
| [`issues/02-add-docs-footer-legal-notices.md`](issues/02-add-docs-footer-legal-notices.md) | Add copyright and trademark notices to the docs site footer            | `enhancement` | -             |
| [`issues/03-fix-installation-page-defects.md`](issues/03-fix-installation-page-defects.md) | Fix defects in the installation and local testing pages                | `bug`         | -             |
| [`issues/04-fix-redirect-and-orphan-page.md`](issues/04-fix-redirect-and-orphan-page.md)   | Fix the metrics_selector redirect and the page missing from SUMMARY.md | `bug`         | -             |
| [`issues/05-add-getting-started-page.md`](issues/05-add-getting-started-page.md)           | Add a Getting started page                                             | `enhancement` | -             |
| [`issues/06-add-cli-reference.md`](issues/06-add-cli-reference.md)                         | Add a complete command-line reference                                  | `enhancement` | -             |
| [`issues/07-add-glossary-faq-get-help.md`](issues/07-add-glossary-faq-get-help.md)         | Add a glossary, a FAQ, and where to get help                           | `enhancement` | -             |
| [`issues/08-document-version-model.md`](issues/08-document-version-model.md)               | Document the version branches, backports, and PR previews              | `enhancement` | -             |
| [`issues/09-mark-unsupported-versions.md`](issues/09-mark-unsupported-versions.md)         | Mark end-of-life and development docs versions                         | `enhancement` | -             |

### fluent/fluent-bit-website

| File                                                                                     | Title                                                                 | Labels                    | Already filed |
| ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------- | ------------------------- | ------------- |
| [`issues/11-fix-website-footer.md`](issues/11-fix-website-footer.md)                     | Add trademark guidelines to the website footer and move the CNCF logo | `bug`                     | -             |
| [`issues/12-fix-accessibility-defects.md`](issues/12-fix-accessibility-defects.md)       | Fix accessibility defects found by an automated scan                  | `bug`, `good first issue` | -             |
| [`issues/13-return-404-add-robots-llms.md`](issues/13-return-404-add-robots-llms.md)     | Return 404 for missing pages and add robots.txt and llms.txt          | `bug`                     | -             |
| [`issues/14-gate-analytics-to-production.md`](issues/14-gate-analytics-to-production.md) | Load Google Analytics only in production builds                       | `bug`                     | -             |
| [`issues/15-update-community-page.md`](issues/15-update-community-page.md)               | Update the Community page                                             | `documentation`           | -             |
| [`issues/16-update-enterprise-page.md`](issues/16-update-enterprise-page.md)             | Update the Enterprise page listing                                    | `enhancement`             | -             |

### fluent/fluent-bit

| File                                                                                 | Title                                               | Labels     | Already filed |
| ------------------------------------------------------------------------------------ | --------------------------------------------------- | ---------- | ------------- |
| [`issues/10-reconcile-maintainer-lists.md`](issues/10-reconcile-maintainer-lists.md) | Confirm which Fluent Bit maintainer list is correct | `question` | -             |

<!-- markdownlint-enable line-length -->

Creating labels, triaging the open docs PRs labeled `waiting-on-code-merge`,
updating `SECURITY.md`, and registering the Fluent Bit sites with CLOMonitor
need maintainer permissions or decisions. They are listed as maintainer actions
in [implementation.md](implementation.md#maintainer-actions) rather than filed
as issues.
