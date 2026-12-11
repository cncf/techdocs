# Contributing

Thanks for contributing to CNCF TechDocs! This page covers the project's test
suite: what it is in scope for, how to run it, and how to extend it when you add
code.

## Testing scope

This repository's content (`docs/`, `analyses/`, and the top-level Markdown
files) is published on
[contribute.cncf.io/techdocs](https://contribute.cncf.io/techdocs/), which is
built by a separate static site generator in its own repository. A push to
`main` only triggers that site's Netlify build hook.

The Docusaurus website build in this repository exists only to produce Netlify
deploy previews for pull requests. It is not the published site. Therefore:

- **In scope:** checks on the content itself: formatting, Markdown lint, links,
  and spelling (`npm run check`). CI runs these checks on every pull request.
- **Best effort only:** the deploy-preview build and its tests. This covers
  `docusaurus.config.ts`, `sidebars*.ts`, `lib/`, `e2e/`, the supporting
  `scripts/`, and the `npm run test:unit`, `test:coverage`, and `test:e2e`
  suites. Keep these working when you change them, but don't open pull requests
  or issues that only expand their test coverage, add coverage gates, or wire
  them into CI. Such proposals are declined.

## Running tests

- `npm run test:unit` - runs unit tests (`node --test`) over `lib/**/*.test.mts`
  and `scripts/**/*.test.mjs`.
- `npm run test:coverage` - runs `test:unit` under c8, gated at 100%
  lines/statements/branches/functions. A drop below 100% fails the gate.
- `npm run test:e2e` - runs the end-to-end suite (`e2e/**/*.test.mjs`), which
  performs real `docusaurus build`s to exercise plugin and build-context wiring
  (for example link rewriting and `editUrl`/`url` computation).
- `npm test` - runs `check` (format/markdown/links/spelling), `test:unit`, and
  `test:e2e` together.
- `npm run typecheck` - type-checks the project with `tsc`.

## Adding tests for new code

- New files under `lib/` (`.mts`) or `scripts/` (`.mjs`) require a shared
  location with a `*.test.mts` / `*.test.mjs` file. `npm run test:coverage`
  enforces a 100% coverage gate, so an uncovered line, branch, or function fails
  that gate when you run it locally before opening a PR. CI only runs
  format/link/markdown/spelling checks; it doesn't run `test:unit`,
  `test:coverage`, or `test:e2e` (see [Testing scope](#testing-scope)).
- If your change affects the deploy-preview build (plugins,
  `docusaurus.config.ts`, sidebars), consider adding or extending an end-to-end
  test in `e2e/` that runs the real build, in addition to any unit tests.
