---
title: CNCF TechDocs Analysis How-To
---

# CNCF TechDocs Analysis How-To

## Audience

This document is for members of the CNCF TechDocs team and others who wish to
conduct or assist with an analysis of a CNCF open-source project's technical
documentation.

## Purpose

The goals of a CNCF technical documentation analysis are to:

- Examine the current project technical documentation and website against the
  CNCF's analysis [criteria].
- Recommend a program of key documentation improvements with the largest return
  on investment. These improvements are documented as _recommendations_ in the
  analysis document, and expanded in a companion
  [implementation plan](./templates/implementation.md) and
  [issues list](./templates/issues-list.md).

The criteria used in the analysis is applicable to projects of all [project
maturity level].

## Doing a Tech Docs Analysis

The tech docs analysis consists of some repository bookkeeping (prerequisites),
then of three overall tasks:

1. Write the analysis document: evaluate the existing project documentation for
   gaps with CNCF [criteria]. Write general recommendations to close the largest
   and most important identified issues.
1. Optionally write an implementation plan that decomposes recommendations to
   specific improvement suggestions, such as the following:
   - Additions and revisions to the docs.
   - Reorganization and website infrastructure changes.
   - Any other work that will close or address issues.
1. Write an issue backlog.

Make suggestions specific without being overly constraining so that a
contributor could solve the problem differently if they have a different
solution. For example, if you propose reorganizing a section then provide an
outline and make it clear that your proposed outline is only one possible
reorganization.

Finally, there are follow-up steps including:

- Creating GitHub issues and a pull request.
- Getting approval from project maintainers.

### Prerequisites

This section assumes you are familiar with GitHub repositories and pull requests
(PRs). If you need a refresher, see
[Get started](https://docs.github.com/en/get-started) from the GitHub docs.

Project analyses are kept in the
[CNCF tech docs repository](https://github.com/cncf/techdocs). Clone and prepare
for

1. Clone the [CNCF tech docs repository](https://github.com/cncf/techdocs).
1. For a new pull request, create a GitHub branch for your analysis.
1. In the CNCF tech docs [analyses] directory, create a folder for the current
   year if needed.
1. In the directory for the current year, create a new directory with the name
   of the project.
1. Copy `analysis.md` and the other templates as needed from [templates].
1. In the copied `analysis.md`, update links to shared documents for its new
   location: change `../criteria.md` to `../../../docs/analysis/criteria.md`,
   `../howto.md` to `../../../docs/analysis/howto.md`, and
   `../../website-guidelines-checklist.md` to
   `../../../docs/website-guidelines-checklist.md`.

### Writing the Analysis document

Follow the steps outlined below as a part of writing the project's analysis
document. Record your findings in the project's
[analysis.md](./templates/analysis.md) file.

1. Define the **scope** of the analysis. Edit "Scope of analysis" to reflect
   URLs and repositories included and excluded from the analysis.
1. Review the in-scope URLs and repositories for compliance with the rubric
   criteria. Note any gaps, as well as any areas that exceed criteria or are
   exceptionally well executed. The current structure spans three sections of
   analysis:
   - Project documentation
   - Contributor documentation
   - Website and infrastructure

   Each section addresses its own areas of criterion, such as Information
   architecture, New user content, and Content maintainability in the Project
   documentation section.

   Write comments to note the most important gaps and best-executed features of
   the documentation.

1. Assign ratings to each criterion based on your comments. The ratings are
   self-explanatory.
1. Write recommendations. The template implies that you'll do this for every
   criterion; the "Recommendations" headings mirror the "Comments" headings.
   However, if some alternative framework makes more sense, use that. For
   example, it might be that two or three of the product documentation criteria
   are improved by reorganizing the documentation. In this case, rather than
   repeat the recommendation to reorganize in each section, write a single
   recommendation and explain how it improves all the areas. This is the first
   step in moving from the analysis to specific, actionable, time-bound backlog
   items.

#### General tips

Things to keep in mind while doing the analysis:

- Look for:
  - Quick wins – low-effort changes that would have a major impact.
  - Large, systemic issues that you can organize a number of issues around.
  - The two or three most important issues that impede documentation
    effectiveness.
  - Anything the project does exceptionally well. We can call these out as
    examples in other evaluations!
- Don't get bogged down in detail when writing comments. Include enough detail
  that you can describe how to implement a suggested solution. A sentence or two
  is sufficient for most issues.
- Keep in mind the overall goal of the technical documentation: to make its
  users more effective. Focus on issues that get in the way of that goal.
- Don't cite open pull requests or their status in the analysis. Pull request
  status is too granular and transitory for an analysis. Describe the state of
  the documentation instead. The implementation plan and issues list can link an
  open pull request that addresses a recommendation, without describing its
  status.
- It is not necessary to come up with a recommendation in every case, especially
  for elements that are satisfactory or if a recommendation would result in
  minimal improvement.
- Don't worry about grammar and style if they don't affect documentation
  effectiveness. If writing style impedes understanding, make a note; otherwise
  move on. An exception: Insist that tasks and procedures be written as clear,
  step-by-step instructions.
- Some of the criteria, especially around contributor documentation, project
  governance, and website infrastructure, are essentially check-boxes. These you
  can quickly investigate, note, and move on. Spend more time analyzing the
  effectiveness of the project documentation.

#### Common issues

Many common issues in open-source software documentation arise because often
content is written by software developers while they are writing the software,
resulting in the following characteristics:

- Focuses around features, not users and use cases.
- Explains technical concepts well, including architecture and design decisions.
- Contains complete reference information for APIs, CLIs, and configuration
  parameters.
- Has missing or incomplete user-oriented "how-to" explanations and operational
  procedures.

Keep the following concerns in mind that might need to be addressed:

- Ambiguity around user roles.
- Missing or unclear task-based documentation.
- Assumptions about the reader's level of knowledge.
- Organization that buries or scatters important information, especially tasks
  and procedures.
- Missing or unclear new-user workflows.

### Writing the implementation plan

If guidance is needed to perform the recommendations, write the implementation
plan. Edit the `implementation.md` file. For small projects and where the
recommendations are independent and time-bound, an implementation plan might not
be necessary and you can move straight to writing the issue backlog.

The gist of the implementation plan is to break down the recommendations in the
analysis document. This is an intermediate stage between general recommendations
and the issues backlog.

If you do write an implementation plan, start with recommendations in the
analysis document. Rewrite the recommendations, making them more specific, with
a suggested (but not mandatory) implementation. For example, if you recommend
reorganizing the documentation, provide a suggested outline, along with an
explanation of the reason for the reorg.

If an open pull request already addresses a recommendation, you can link it from
the plan so that contributors don't duplicate the work. Link the pull request,
but don't describe its status, which changes.

### Writing an issues backlog

Write an issues backlog. Edit `issues-list.md`.

The goal of writing an issues backlog is to offer project contributors the
opportunity to make the recommended changes.

Rewrite each action in the implementation plan. If possible, break large actions
into smaller issues. Each issue should be:

- Independent. As much as possible, no issue should have another issue as a
  prerequisite. A contributor should be able to choose an issue, resolve it, and
  close it without reference to any other issues.
- Time-bound. A contributor should be able to complete an issue in a reasonably
  short time, say a few hours or a couple of days at most.

Make the suggested solution even more specific. At this point, the issue should
almost be a recipe for making the doc improvement, with the caveat that a
contributor is not required to implement the solution as suggested in the issue.

## Next Steps

### Including supporting documentation

If you have supporting material that might be helpful to a contributor working
on the documentation issues, include them in the directory with the other
documents. For example, you might inventory the existing tech doc pages in a
spreadsheet; in this case, include a CSV file of the inventory.

### Creating a pull request

If you have not created a pull request with the analysis documents, do so now.
Tag project maintainers and CNCF documentation staff, and ask for comments.

### Getting contributor feedback

If you haven't met with the project's maintainers yet, do so before you create
the issues in GitHub. Ideally you'd like to have an online meeting with any
interested parties to get feedback on the analysis and implementation plan.

### Creating GitHub issues

Create issues in the project documentation GitHub repository for:

- Each issues in the [issues list].
- An umbrella issue that provides a context for the previously created
  individual issues.

[analyses]: ../../analyses
[criteria]: ./criteria.md
[project maturity level]: https://www.cncf.io/project-metrics
[templates]: ./templates/index.md
[issues list]: ./templates/issues-list.md
