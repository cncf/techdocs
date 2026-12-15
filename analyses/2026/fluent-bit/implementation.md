---
title: Implementing Fluent Bit Doc Improvements
tags: [Fluent Bit]
---

<!-- markdownlint-disable no-duplicate-heading -->

## Introduction

This document provides actionable suggestions for improving the Fluent Bit
technical documentation and website.

For an analysis and general discussion of recommendations on Fluent Bit
technical documentation, see [analysis.md](analysis.md). This is an
**AI-drafted** plan, pending review by a CNCF technical writer (see
[cncf/techdocs#482](https://github.com/cncf/techdocs/issues/482)).

### Recommendations, requirements, and best practices

This analysis measures documentation against CNCF project maturity standards and
suggests possible improvements. In most cases there is more than one way to do
things. Few recommendations here are meant to be prescriptive. Rather,
recommendations are based on documentation best practices as understood by the
reviewers. The recommended implementations represent the reviewers' experience
with how to apply those best practices. In other words, borrowing terminology
from the lexicon of [RFCs](https://www.rfc-editor.org/rfc/rfc2119), the changes
described here should be understood as "recommended" or "should" at the
strongest, and "optional" or "may" in many cases. Any "must" or "required"
actions are clearly denoted as such, and pertain to legal requirements such as
copyright and licensing issues.

The top-level documentation recommendations for this project are:

1. Meet the legal requirements on both sites: a license for the docs repository,
   and copyright and trademark notices in both footers (**must**).
2. Give new users a path through the docs: a "Getting started" page, correct
   installation pages, a CLI reference, and a glossary and FAQ.
3. Write down the docs version model and make the published versions match it.
4. Repair the website's footer, community page, Enterprise page, accessibility
   defects, and HTTP status codes.
5. Align the maintainer lists with `fluent/.project` and make contributor
   material easy to find from the sites.

Each high-level action lists the issues in [issues.md](issues.md) that implement
it. Actions that only maintainers can take, such as creating labels, are listed
under [Maintainer actions](#maintainer-actions) instead of as issues.

## High-level action 1: Legal requirements

### Issue 1: Add a license file for the documentation

`fluent/fluent-bit-docs` has no `LICENSE` file, so GitHub reports no license and
CLOMonitor scores the repository's license check 0. Choose a documentation
license (CNCF projects usually use CC BY 4.0) and add it to the root of the
repository and to every maintained version branch. This is a **must**.

### Issue 2: Add copyright and trademark notices to the docs site footer

The docs site footer is empty. Configure the GitBook site footer with a
copyright notice that names the Fluent Bit Authors and with the Linux Foundation
trademark text or a link to its Trademark Usage page. This is a **must**.

### Issue 11: Fix the website footer

The website footer has a stale copyright year (2015-2025), no trademark notice,
16 placeholder links, and an email form that doesn't submit anywhere. Add the
trademark text, generate the year at build time, link the legal links to the
Linux Foundation policies, move the CNCF logo to the footer, and remove or fill
in the placeholder links. The legal notice is a **must**.

## High-level action 2: New user path

### Issue 5: Add a "Getting started" page

Add a page that takes a new user from installation to a running pipeline:
install a package or run the container, run the `dummy` input to the `stdout`
output, confirm the output, and read next about configuration and the data
pipeline. Link it from the docs landing page, and point the website's "Get
started" button at it.

### Issue 3: Fix defects in the installation and local testing pages

Fix the defects found by the freshness spot-check on the Ubuntu, Kubernetes,
local testing, and configuration pages. While fixing them, add a prerequisites
list and a "Next steps" section to each installation page, and move the repeated
Linux package steps to the "Linux packages" page.

### Issue 6: Add a complete CLI reference

Add a page that lists every `fluent-bit` command-line flag, generated from
`fluent-bit --help` so that it can be refreshed at each release.

### Issue 7: Add a glossary, a FAQ, and "get help" information

Add a glossary based on "Key concepts", a FAQ linked from Troubleshooting, and a
"Get help" section that names Slack, GitHub issues, and GitHub Discussions.

## High-level action 3: Versioning

### Issue 8: Document the version model, backports, and PR previews

Explain in `CONTRIBUTING.md` which branch feeds which GitBook variant, when a
change needs a backport, how backports are made, and how to use the GitBook
preview that each PR gets.

### Issue 9: Mark unsupported and development versions

Add a banner to end-of-life versions and stop search engines from indexing the
`dev-5.2` and end-of-life variants. Consider limiting `llms.txt` to supported
versions.

### Issue 4: Fix the broken redirect and the orphan page

Fix the `processor/metrics_selector` redirect in `.gitbook.yaml` and add
`files-schema-structure.md` to `SUMMARY.md` or remove it.

## High-level action 4: Website repairs

### Issue 12: Fix accessibility defects found by the scan

Fix the icon-only button, the icon-only footer links, the zoom restriction, the
missing `h1` on How it works, the CNCF logo `alt` text, and the GitHub star
button `aria-label`. Then run a full scan in a browser.

### Issue 13: Return 404 for missing pages and add `robots.txt` and `llms.txt`

Configure Cloudflare Pages to serve the Hugo `404.html` with HTTP 404, and add a
`robots.txt` and an `llms.txt` that points to the docs.

### Issue 14: Load Google Analytics only in production

Gate the Google Analytics tag to production builds and record who holds the
analytics, Search Console, and GitBook accounts.

### Issue 15: Update the Community page

Make the meeting title and cadence agree, link to a calendar invite, and add
GitHub Discussions, the code of conduct, and the contributor guides.

### Issue 16: Update the Enterprise page

Alphabetize or randomize the list, fix the "open a pull request" instruction,
link each company to a page about its Fluent Bit support, and document vetting.

## High-level action 5: Maintainers and contributors

### Issue 10: Reconcile the maintainer lists with `fluent/.project`

Make the `MAINTAINERS.md` files in the docs, website, and code repositories
agree with `fluent/.project` `maintainers.yaml`, or state that they are subsets
and link to it.

## Maintainer actions

These items need maintainer permissions or decisions, so they aren't filed as
issues:

- Create `documentation` and `good first issue` labels in
  `fluent/fluent-bit-docs`, and apply them to the issues filed from this
  analysis.
- Triage the 76 open docs PRs labeled `waiting-on-code-merge`, starting with the
  oldest (2020).
- Update the supported versions table in `fluent/fluent-bit` `SECURITY.md`.
- List docs.fluentbit.io and fluentbit.io in `fluent/.project` so that
  CLOMonitor checks the Fluent Bit sites, and add a scheduled `afdocs check`
  run.
- Decide whether to add a reviewer role to the contributor ladder in
  `GOVERNANCE.md`.
