---
title: 'Load Google Analytics only in production builds'
labels: [bug]
repo: https://github.com/fluent/fluent-bit-website/issues
---

## Description

`config.toml` sets `googleAnalytics = "G-93T2VC0VBC"` with no environment check,
so Cloudflare Pages PR previews (for example
`release-v5-2-2.fluent-bit-website.pages.dev`) send page views to the production
property. This mixes test traffic with real traffic.

No document names who holds the Google Analytics property, Google Search
Console, or the GitBook organization for the docs site.

## Completion criteria

- The analytics tag is rendered only in production builds, for example with
  `hugo.IsProduction` and `HUGO_ENV=production` set only for the production
  deploy.
- `README.md` or `MAINTAINERS.md` names who has custody of the analytics, Search
  Console, and GitBook accounts.

## Related material

This issue tracks recommended changes resulting from an analysis of the Fluent
Bit documentation commissioned by CNCF. The analysis and supporting documents
are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/fluent-bit`. See
[cncf/techdocs#482](https://github.com/cncf/techdocs/issues/482).

- [ ] To be filed in `fluent/fluent-bit-website`
