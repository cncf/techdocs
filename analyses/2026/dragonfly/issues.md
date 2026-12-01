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
accepted by the Dragonfly maintainers.

## Issues

This is a list of issues representing the recommended work on the Dragonfly
website and technical documentation, grouped by the high-level actions in
[implementation.md](implementation.md).

### Issue: Fix mobile responsiveness

Reproduce and fix the layout problems reported in
[dragonflyoss/d7y.io#427](https://github.com/dragonflyoss/d7y.io/issues/427) at
common breakpoints (360px, 768px, 1024px), confirming the top-nav, sidebar,
in-page TOC, and search modal are all usable on a small viewport.

- [ ] `https://github.com/dragonflyoss/d7y.io/issues/427` (already filed;
      consider re-prioritizing)

### Issue: Run and record an accessibility audit

Run an automated accessibility scan plus a manual keyboard-only navigation check
on the home page, Quick Start, Architecture, FAQ, and one Reference page. File
follow-up issues for any findings (contrast, missing alt text, heading order).

- [ ] To be filed in `dragonflyoss/d7y.io`

### Issue: Add a persona / "who is this for" section

Add a short section identifying the primary doc audiences (application teams,
cluster operators, Web Console administrators) and link it from Quick Start and
Operations.

- [ ] To be filed in `dragonflyoss/d7y.io`

### Issue: Expand the FAQ into a troubleshooting reference

Reorganize `docs/FAQ.md` by symptom (scheduling failures, piece/transfer errors,
Seed Peer unreachable, Manager/Web-Console login issues), each with cause and
remedy, in addition to the two existing topics.

- [ ] To be filed in `dragonflyoss/d7y.io`

### Issue: Add a single happy-path "first download" tutorial

Write one end-to-end tutorial chaining install (Quick Start) → configure (a
container-runtime integration page) → confirm (observability dashboard), and
link it from the end of Quick Start.

- [ ] To be filed in `dragonflyoss/d7y.io`

### Issue: Document injector configuration

Add the missing injector configuration reference content.

- [ ] `https://github.com/dragonflyoss/d7y.io/issues/481` (already filed)

### Issue: Document namespace-level injection and config reference

Add the missing namespace-level injection and configuration reference content.

- [ ] `https://github.com/dragonflyoss/d7y.io/issues/428` (already filed)

### Issue: Document the `dfget` digest option

Add reference documentation for the digest flag/behavior referenced in
[#359](https://github.com/dragonflyoss/d7y.io/issues/359).

- [ ] `https://github.com/dragonflyoss/d7y.io/issues/359` (already filed)

### Issue: Triage and label existing docs-repo issues

Add effort/expertise labels (`good first issue`, `help wanted`, etc.) and a
descriptive body (affected page, what's missing, suggested remedy) to `#481`,
`#428`, and `#359`.

- [ ] To be filed in `dragonflyoss/d7y.io`

### Issue: Surface "how to contribute to these docs" from the live site

Link the docs repo's `README.md` "Add or Update Docs" section from the published
site (footer or sidebar), rather than relying only on per-page "Edit this page"
links.

- [ ] To be filed in `dragonflyoss/d7y.io`

### Issue: Publish `llms.txt` and Markdown-equivalent pages

Generate `llms.txt` at the site root at build time, and investigate serving a
Markdown version of each page at the same URL with `.md` appended.

- [ ] To be filed in `dragonflyoss/d7y.io`

### Issue: Add a lightweight Community page to the site

Add a short Community page or footer section linking to Slack, meeting
calendar/notes, and GitHub Discussions.

- [ ] To be filed in `dragonflyoss/d7y.io`

### Issue: Confirm analytics/indexing scoping for non-production deploys

Verify Netlify preview/branch deploys do not report to the production GA4
property and are excluded from search-engine indexing.

- [ ] To be filed in `dragonflyoss/d7y.io`
