---
title: 'Return 404 for missing pages and add robots.txt and llms.txt'
labels: [bug]
repo: https://github.com/fluent/fluent-bit-website/issues
---

## Description

https://fluentbit.io returns HTTP 200 and the homepage for any path that doesn't
exist, including `/robots.txt` and `/llms.txt`. Because of these "soft 404s",
search engines and link checkers can't detect broken links, and crawlers get
HTML where they expect a text file.

## Completion criteria

- The repository has a `layouts/404.html` template. It has none now, so Hugo
  generates no `404.html`, which is the likely cause of the soft 404s.
- Missing paths return HTTP 404 with that page. On Cloudflare Pages this works
  when `404.html` is at the root of the output directory.
- `/robots.txt` allows indexing and points to `sitemap.xml`.
- `/llms.txt` describes the project and links to
  https://docs.fluentbit.io/manual/llms.txt.

## Related material

This issue tracks recommended changes resulting from an analysis of the Fluent
Bit documentation commissioned by CNCF. The analysis and supporting documents
are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/fluent-bit`. See
[cncf/techdocs#482](https://github.com/cncf/techdocs/issues/482).

- [ ] To be filed in `fluent/fluent-bit-website`
