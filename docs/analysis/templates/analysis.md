---
title: _PROJECT_ Documentation Analysis
tags: [_PROJECT_]
created: YYYY-MM-DD
modified: YYYY-MM-DD
toc_max_heading_level: 4
author: _NAME_
author GitHub handle: _HANDLE_
project website: _PROJECT-WEBSITE_
project docs main page: _PROJECT-DOC-URL_
project docs GitHub repo: _PROJECT-DOC-REPO_
---

<!-- markdownlint-disable no-duplicate-heading -->

## About this template

To use this template:

1. Create a copy of this file with the same `analysis.md` filename.
1. Search and replace `_PROJECT_`, `_NAME_`, `_HANDLE_`, and the other project
   placeholders with their actual values in the front matter and throughout this
   document.
1. For each analysis area in this document, such as Information Architecture,
   copy and paste the questions for the area from [criteria.md](../criteria.md).
   Then answer the questions. Do not include any questions that aren't in
   criteria.md.
1. Optionally follow the questions with comments about the area, such as
   strengths and weaknesses.
1. Add comments for a section as indicated and provide ratings for areas in the
   ratings tables.

For the full analysis procedure, see [Analysis how-to](../howto.md).

> Author's Note: Delete this "About this template" section after you have
> customized this template for a specific project. Create the link to the
> project website in the introduction.

## Introduction

This document is an analysis of the effectiveness and completeness of the
[_PROJECT_] open source software (OSS) project's documentation and website. It
is funded by the CNCF Foundation as part of its overall effort to incubate,
grow, and graduate open source cloud native software projects.

According to CNCF best practices guidelines, effective documentation is a
prerequisite for program graduation. The documentation analysis is the first
step of a CNCF process aimed at assisting projects with their documentation
efforts.

### Purpose

This document was written to analyze the current state of _PROJECT_
documentation. It aims to provide project leaders with an informed understanding
of potential problems in current project documentation. Optionally, a second
[implementation](implementation.md) document, outlines an actionable plan for
improvement and a third document is an [issues list](issues-list.md) to be added
to the project documentation repository. These issues can be taken up by
contributors to improve the documentation.

This document:

- Analyzes the current _PROJECT_ technical documentation and website.
- Compares existing documentation against the CNCF’s standards.
- Recommends a program of key improvements with the largest return on
  investment.

### Scope of analysis

The documentation discussed here includes the entire contents of the website,
the technical documentation, and documentation for contributors and users on the
_PROJECT_ GitHub repository.

The _PROJECT_ website and documentation are written in [Markdown, ReStructured
Text, other] and are compiled using the [Hugo, Docusaurus, Sphinx, other] static
site generator with the [Docsy, other] theme and served from [the Netlify
platform, other]. The site's code is stored on the _PROJECT_ GitHub repo.

#### In scope

- Website: _PROJECT-WEBSITE_
- Documentation: _PROJECT-DOC-URL_
- Website repo: _PROJECT-DOC-REPO_
- _[Other; might include a demo server, governance site, or other relevant
  repositories]_

#### Out of scope

- Other _PROJECT_ repos: _[In general, do not include sub-projects or related
  "ecosystem" projects]_

### How this document is organized

This document is divided into three sections that represent three major areas of
concern:

- **Project documentation:** concerns documentation for users of the _PROJECT_
  software, aimed at people who intend to use the project software.
- **Contributor documentation:** concerns documentation for new and existing
  contributors to the _PROJECT_ OSS project.
- **Website:** concerns the mechanics of publishing the documentation, and
  includes branding, website structure, and maintainability.

Each section begins with summary ratings based on a rubric with appropriate
[criteria](../criteria.md) ratings for the section, then proceeds to:

- **Comments**: observations about the existing documentation, including answers
  to questions from the criteria specification. Comments focus on how it does or
  does not help _PROJECT_ users achieve their goals.
- **Recommendations**: suggested changes that would improve the effectiveness of
  the documentation.

> Author's Note: We recommend writing implementation notes only for large
> projects. An implementation plan can bridge the gap between the high-level
> recommendations in this document and individual issues entered in the doc
> repo. Remove the sentences about the implementation doc if you didn't write
> one.

An optional accompanying [implementation] document breaks the recommendations
down into concrete actions that can be implemented by project contributors. Its
focus is on drilling down to specific, achievable work that can be completed in
constrained blocks of time. Ultimately, the implementation items are decomposed
into a series of issues and entered on GitHub `PROJECT-DOC-WEBSITE/issues`.

### How to use this document

Readers interested only in actionable improvements should skip this document and
read the [implementation](implementation.md) plan (if provided) and
[issues list](issues-list.md).

Readers interested in the current state of the documentation and the reasoning
behind the recommendations should read the section of this document pertaining
to their area of concern:

- [Project documentation](#project-documentation)
- [Contributor documentation](#contributor-documentation)
- [Website and documentation infrastructure](#website-and-infrastructure)

Examples of CNCF documentation that demonstrate the analysis criteria are linked
from the [criteria](../criteria.md) specification.

#### Recommendations, requirements, and best practices

This analysis measures documentation against CNCF standards applicable to all
maturity levels, and suggests possible improvements. In most cases there is more
than one way to do things. Few recommendations here are meant to be
prescriptive. Rather, the recommended implementations represent the reviewers'
experience with how to apply documentation best practices. In other words,
borrowing terminology from the lexicon of
[RFCs](https://www.rfc-editor.org/rfc/rfc2119), the changes described here
should be understood as "recommended" or "should" at the strongest, and
"optional" or "may" in many cases. Any "must" or "required" actions are clearly
denoted as such, and pertain to legal requirements such as copyright and
licensing issues.

## Project documentation

> Author's Note: Pick the CNCF maturity level of the project:

_PROJECT_ is a **graduated** project of CNCF. This means that the project should
have _very high_ standards for documentation.

> or use:

_PROJECT_ is an **incubating** project of CNCF. This means that the project
should be _developing_ professional-quality, criteria-based documentation
alongside the project code.

| Criterion                  | [Rating (1-5)](#rating-values) |
| -------------------------- | ------------------------------ |
| Information architecture   | [rating (1-5)]                 |
| New user content           | [rating (1-5)]                 |
| Content maintainability    | [rating (1-5)]                 |
| Content creation processes | [rating (1-5)]                 |
| Inclusive language         | [rating (1-5)]                 |

### Comments

> Author's Note: make any overall comments about the Project Documentation here.

The following sections contain brief assessments of each element of the Project
Documentation rubric.

> Author's Note: For each heading below, discuss how well the in-scope items,
> and especially the technical documentation, meet these criteria.

#### Information architecture

The overall structure (pages/subpages/sections/subsections) of the project
documentation.

We evaluate on the following:

> Author's Note: Copy evaluation questions from criteria.md and answer them.
> [evaluation questions](../criteria.md#information-architecture-questions).
> Follow with any general comments about the area which can include strengths
> and weaknesses.

#### New user content

New users are the most avid users of documentation, and need content
specifically for them.

We evaluate on the following:

> Author's Note: Copy evaluation questions from criteria.md and answer them.
> [evaluation questions](../criteria.md#new-user-content-questions). Follow with
> any general comments about the area which can include strengths and
> weaknesses.

#### Content maintainability & site mechanics

As a project scales, concerns like localized (translated) content and versioning
become large maintenance burdens, particularly if you don’t plan for them.

We evaluate on the following:

> Author's Note: Copy evaluation questions from criteria.md and answer them.
> [evaluation questions](../criteria.md#content-maintainability-and-site-mechanics-questions).
> Follow with any general comments about the area which can include strengths
> and weaknesses.

#### Content creation processes

Documentation is only as useful as it is accurate and well-maintained, and
requires the same kind of review and approval processes as code.

We evaluate on the following:

> Author's Note: Copy evaluation questions from criteria.md and answer them.
> [evaluation questions](../criteria.md#content-creation-processes-questions).
> Follow with any general comments about the area which can include strengths
> and weaknesses.

#### Inclusive language

Creating inclusive project communities is a key goal for all CNCF projects.

We evaluate on the following:

> Author's Note: Copy evaluation questions from criteria.md and answer them.
> [evaluation questions](../criteria.md#inclusive-language-questions). Follow
> with any general comments about the area which can include strengths and
> weaknesses.

### Recommendations

> Author's Note: Write general recommendations based on the comments from the
> previous section.

#### Information architecture

#### New user content

#### Content maintainability & site mechanics

#### Content creation processes

#### Inclusive language

## Contributor documentation

> Author's Note: Pick the CNCF maturity level of the project:

_PROJECT_ is a **graduated** project of CNCF. This means that the project should
have _very high_ standards for documentation.

> or use:

_PROJECT_ is an **incubating** project of CNCF. This means that the project
should be _developing_ professional-quality, criteria-based documentation
alongside the project code.

| Criterion                                 | [Rating (1-5)](#rating-values) |
| ----------------------------------------- | ------------------------------ |
| Communication methods documented          | [rating (1-5)]                 |
| Beginner friendly issue backlog           | [rating (1-5)]                 |
| “New contributor” getting started content | [rating (1-5)]                 |
| Project governance documentation          | [rating (1-5)]                 |

### Comments

> Author's Note: make any overall comments about the Contributor Documentation
> here.

The following sections contain brief assessments of each element of the
Contributor Documentation rubric.

> Author's Note: For each heading below, discuss how well the in-scope items
> meet these criteria. Keep in mind that much of the contributor documentation
> might be contained in the documentation repository.

#### Communication methods documented

One of the easiest ways to attract new contributors is making sure they know how
to reach you.

We evaluate on the following:

> Author's Note: Copy evaluation questions from criteria.md and answer them.
> [evaluation questions](../criteria.md#communication-methods-documented-questions).
> Follow with any general comments about the area which can include strengths
> and weaknesses.

#### Beginner friendly issue backlog

We evaluate on the following:

> Author's Note: Copy evaluation questions from criteria.md and answer them.
> [evaluation questions](../criteria.md#beginner-friendly-issue-backlog-questions).
> Follow with any general comments about the area which can include strengths
> and weaknesses.

#### New contributor getting started content

Open source is complex and projects have many processes to manage that. Are
processes easy to understand and written down so that new contributors can jump
in easily?

We evaluate on the following:

> Author's Note: Copy evaluation questions from criteria.md and answer them.
> [evaluation questions](../criteria.md#new-contributor-getting-started-content-questions).
> Follow with any general comments about the area which can include strengths
> and weaknesses.

#### Project governance documentation

One of the CNCF’s core project values is open governance.

We evaluate on the following:

> Author's Note: Copy evaluation questions from criteria.md and answer them.
> [evaluation questions](../criteria.md#project-governance-documentation-questions).
> Follow with any general comments about the area which can include strengths
> and weaknesses.

### Recommendations

> Author's Note: Write general recommendations based on the comments from the
> previous section.

#### Communication methods documented

#### Beginner friendly issue backlog

#### New contributor getting started content

#### Project governance documentation

## Website and infrastructure

> Author's Note: Pick the CNCF maturity level of the project:

_PROJECT_ is a **graduated** project of CNCF. This means that the project should
have _very high_ standards for documentation.

> or use:

_PROJECT_ is an **incubating** project of CNCF. This means that the project
should be _developing_ professional-quality, criteria-based documentation
alongside the project code.

| Criterion                             | [Rating (1-5)](#rating-values) |
| ------------------------------------- | ------------------------------ |
| Core website requirements             | [rating (1-5)]                 |
| Usability, accessibility, and devices | [rating (1-5)]                 |
| Branding and design                   | [rating (1-5)]                 |
| Case studies and social proof         | [rating (1-5)]                 |
| SEO, Analytics, and site-local search | [rating (1-5)]                 |
| Maintenance planning                  | [rating (1-5)]                 |
| AI agent readiness                    | [rating (1-5)]                 |

### Comments

> Author's Note: make any overall comments about the Website and documentation
> infrastructure here.

The following sections contain brief assessments of each element of the Website
and documentation infrastructure rubric.

> Author's Note: for each heading below, discuss how well the in-scope items
> meet these criteria. Keep in mind that much of the website infrastructure
> criteria depend on the tools (static site generator, website framework and
> hosting, analytics tools, etc.) and processes (project CI, release procedures,
> governance, etc.) used to produce the documentation.

#### Core website requirements

The core, or minimal, set of requirements include a check that source files for
_all website pages_ should reside in a single repo. Among other problems,
keeping source files in two places:

- confuses contributors
- requires you to keep two sources in sync
- increases the likelihood of errors
- makes it more complicated to generate the documentation from source files

Ideally, all website files should be in the **website repo** itself.
Alternatively, files should be brought into the website repo via git submodules

If a project chooses to keep source files in multiple repos, they need a clearly
documented strategy for managing mirrored files and new contributions.

The core requirements also include criteria for maturity levels but are
applicable to all maturity levels.

We evaluate on the following:

> Author's Note: Copy evaluation questions from criteria.md and answer them.
> [evaluation questions](../criteria.md#core-website-requirements-questions).
> Follow with any general comments about the area which can include strengths
> and weaknesses.

#### Usability, accessibility and devices

Most CNCF websites are accessed from mobile and other non-desktop devices at
least 10-20% of the time. Planning for this early in the website's design will
be much less effort than retrofitting a desktop-first design.

See also:

- [mobile-first](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Responsive/Mobile_first)
- [accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility)

It is up to each project to set their own guidelines.

We evaluate on the following:

> Author's Note: Copy evaluation questions from criteria.md and answer them.
> [evaluation questions](../criteria.md#usability-accessibility-and-devices-questions).
> Follow with any general comments about the area which can include strengths
> and weaknesses.

#### Branding and design

CNCF seeks to support enterprise-ready open source software. A key aspect of
this is branding and marketing.

We evaluate on the following:

> Author's Note: Copy evaluation questions from criteria.md and answer them.
> [evaluation questions](../criteria.md#branding-and-design-questions). Follow
> with any general comments about the area which can include strengths and
> weaknesses.

#### Case studies and social proof

One of the best ways to advertise an open source project is to show other
organizations using it.

We evaluate on the following:

> Author's Note: Copy evaluation questions from criteria.md and answer them.
> [evaluation questions](../criteria.md#case-studies-and-social-proof-questions).
> Follow with any general comments about the area which can include strengths
> and weaknesses.

#### SEO, Analytics and site-local search

SEO helps users find the project and it's documentation, and analytics helps you
monitor site traffic and diagnose issues like page 404s. Intra-site search,
while optional, can offer the readers a site-focused search results.

We evaluate on the following:

> Author's Note: Copy evaluation questions from criteria.md and answer them.
> [evaluation questions](../criteria.md#seo-analytics-and-site-local-search-questions).
> Follow with any general comments about the area which can include strengths
> and weaknesses.

#### Maintenance planning

Website maintenance is an important part of project success, especially when
project maintainers aren’t web developers.

We evaluate on the following:

> Author's Note: Copy evaluation questions from criteria.md and answer them.
> [evaluation questions](../criteria.md#maintenance-planning-questions). Follow
> with any general comments about the area which can include strengths and
> weaknesses.

#### AI Agent Readiness

AI agents—coding assistants, bots, and agentic search tools—increasingly read
documentation on a user's behalf, making them a new audience alongside human
readers. Preparing your site for them lets agents retrieve accurate, up-to-date
answers and send users back to the project, rather than relying on stale or
third-party sources that can misrepresent it. Many agent-readiness practices,
such as serving clean Markdown, rendering content server-side, and publishing an
`llms.txt` index of your key pages, also make the documentation faster, more
portable, and easier to maintain.

We evaluate on the following:

> Author's Note: Copy evaluation questions from criteria.md and answer them.
> [evaluation questions](../criteria.md#ai-agent-readiness-questions). Follow
> with any general comments about the area which can include strengths and
> weaknesses.

### Recommendations

> Author's Note: Write general recommendations based on the comments from the
> previous section.

#### Core website requirements

#### Usability, accessibility and devices

#### Branding and design

#### Case studies and social proof

#### SEO, Analytics and site-local search

#### Maintenance planning

#### AI Agent Readiness

#### References

##### Rating values

The numeric rating values used in this document are as follows

1. Not present
2. Needs improvement
3. Meets standards
4. Meets or exceeds standards
5. Exemplary

#### Links

- [issues list](issues-list.md)
- [rfc-spec](https://www.rfc-editor.org/rfc/rfc2119)
- [website guidelines](../../website-guidelines-checklist.md)
