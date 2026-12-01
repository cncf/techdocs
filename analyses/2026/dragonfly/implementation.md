---
title: Implementing Dragonfly Doc Improvements
tags: [Dragonfly]
cSpell:ignore: dragonflyoss dfget
---

<!-- markdownlint-disable no-duplicate-heading -->

## Introduction

This document provides actionable suggestions for improving the Dragonfly
technical documentation.

For an analysis and general discussion of recommendations on Dragonfly technical
documentation, see [analysis.md](analysis.md). This is an **AI-drafted** plan,
pending review by a CNCF technical writer (see
[cncf/techdocs#335](https://github.com/cncf/techdocs/issues/335)).

### Recommendations, requirements, and best practices

This analysis measures documentation against CNCF project maturity standards and
suggests possible improvements. In most cases there is more than one way to do
things. Few recommendations here are meant to be prescriptive. Rather,
recommendations are based on documentation best practices as understood by the
reviewers. The recommended implementations represent the reviewers' experience
with how to apply those best practices. In other words, borrowing terminology
from the lexicon of [RFCs][rfc-keywords], the changes described here should be
understood as "recommended" or "should" at the strongest, and "optional" or
"may" in many cases. Any "must" or "required" actions are clearly denoted as
such, and pertain to legal requirements such as copyright and licensing issues.

The top-level documentation recommendations for this project are:

1. Close the mobile-responsiveness gap (already tracked in
   [dragonflyoss/d7y.io#427](https://github.com/dragonflyoss/d7y.io/issues/427))
   and establish a basic accessibility baseline.
2. Grow the troubleshooting/FAQ surface and add a persona map and a single
   happy-path tutorial, since these are the biggest gaps for new and existing
   users of a graduated project.
3. Improve the beginner-friendliness of the docs repo's own issue backlog
   (labels, issue bodies) and surface the existing "how to contribute docs"
   guide from the published site.
4. Add baseline AI-agent-readiness assets (`llms.txt`, Markdown-equivalent
   pages) and a lightweight community/adopters presence on the site.

## High-level action 1: Usability and accessibility baseline

### Issue 1: Fix mobile responsiveness

Related material:
[dragonflyoss/d7y.io#427](https://github.com/dragonflyoss/d7y.io/issues/427).

Reproduce the reported layout problems at common breakpoints (360px, 768px,
1024px) using browser dev tools, identify the offending CSS/theme customizations
in `src/css/custom.css` or theme overrides, and fix or adjust them. Confirm the
top-nav, sidebar, in-page TOC, and Algolia search modal are all usable on a
small viewport after the fix.

### Issue 2: Run and record an accessibility pass

Run an automated accessibility scanner (for example, axe DevTools or Lighthouse
accessibility audit) against the home page, Quick Start, Architecture, FAQ, and
one Reference page. Record findings (color contrast, missing alt text, heading
order, keyboard-only navigation) as a short report or as new issues, and fix any
quick wins (for example, missing `alt` text on diagrams).

## High-level action 2: Close the biggest project-documentation gaps

### Issue 1: Add a persona / "who is this for" section

Add a short section — either a new page under `introduction.md` or a callout
near the top of the Getting Started category — naming the primary audiences: (1)
application teams who consume Dragonfly transparently through a Peer proxy, (2)
cluster operators who deploy and operate Manager, Scheduler, and Seed Peer, and
(3) Web Console administrators. Link to it from Quick Start and from the
Operations category landing content.

### Issue 2: Expand the FAQ into a troubleshooting reference

Reorganize `docs/FAQ.md` (and/or add new pages) by symptom rather than as an
unordered list: scheduling failures, piece/transfer errors, Seed Peer
unreachable, Manager/Web-Console login issues, and the existing two topics (log
level, 500 errors). For each symptom, include: what the user sees, likely
cause(s), and the fix, following the Prerequisites/Procedure/Result outline
recommended in the [issue template](../../../docs/analysis/templates/issue.md).

### Issue 3: Add a single happy-path "first download" tutorial

Write one end-to-end tutorial that chains Quick Start (install) with a
container-runtime integration page (configure) and a confirmation step (observe
a P2P-served pull, for example via the Grafana/observability dashboard
referenced under Operations > Observability). Link to it from the end of Quick
Start as a "Next steps" callout.

### Issue 4: Review and merge the open docs-reference pull requests

[#481](https://github.com/dragonflyoss/d7y.io/pull/481) (injector configuration
reference), [#428](https://github.com/dragonflyoss/d7y.io/pull/428)
(namespace-level injection and config reference), and
[#359](https://github.com/dragonflyoss/d7y.io/pull/359) (digest option for
`dfget`) are open pull requests that already add the missing reference content
to `docs/reference/configuration/` and `docs/reference/commands/` respectively.
Review them, request any changes needed, and merge so the reference content
ships.

## High-level action 3: Make the docs backlog beginner-friendly

### Issue 1: Triage and label existing docs-repo issues

Add an effort/expertise label (`good first issue`, `help wanted`, or similar) to
[#348](https://github.com/dragonflyoss/d7y.io/issues/348) (Netlify build image
update), the docs repo's only open issue without a triage label.
[#427](https://github.com/dragonflyoss/d7y.io/issues/427) is already labeled
`bug`. `#481`, `#428`, and `#359` are open pull requests, not issues; they
already have descriptive bodies and need maintainer review, not triage (see
action 2, issue 4).

### Issue 2: Surface "how to contribute to these docs" from the live site

Link the docs repo's `README.md` "Add or Update Docs" instructions from the
published site — for example, a footer or sidebar "Contribute to these docs"
link pointing to the README section — so a reader of the live docs can find
contribution instructions without relying solely on per-page "Edit this page"
links.

## High-level action 4: Strengthen site infrastructure and community presence

### Issue 1: Publish `llms.txt` and Markdown-equivalent pages

Add a build step that generates `llms.txt` at the site root (H1 title,
blockquote summary, H2 sections linking to key docs pages) and, if feasible
within the Docusaurus build, serve a Markdown version of each page at the same
URL with `.md` appended.

### Issue 2: Add a lightweight Community page to the site

Add a short "Community" page or footer section on d7y.io linking to the CNCF
Slack channel, meeting calendar/notes, and GitHub Discussions, instead of
relying solely on the `dragonflyoss/dragonfly#community` README anchor.

### Issue 3: Confirm analytics/indexing scoping for non-production deploys

Verify that Netlify deploy-preview and non-default-branch builds do not report
to the production GA4 property and are excluded from search-engine indexing (for
example, via `noindex` headers or `robots.txt` on preview deploys).

[rfc-keywords]: https://www.rfc-editor.org/rfc/rfc2119
