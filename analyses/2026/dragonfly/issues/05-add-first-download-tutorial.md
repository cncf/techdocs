---
title:
  Signpost the Lightweight Deployment walkthrough as the end-to-end tutorial
labels: [documentation]
repo: https://github.com/dragonflyoss/d7y.io/issues
cSpell:ignore: dragonflyoss
---

## Description

Audience: new users installing Dragonfly for the first time.

Type: Task.

An end-to-end "first download" tutorial already exists at Quick Start >
Kubernetes > Lightweight Deployment (kind cluster, `helm install`, a "Verify"
step, and timed pulls showing back-to-source versus peer-cache performance). It
is not currently signposted as the tutorial. Add a "Next steps" callout at the
end of Quick Start pointing to it, link to it from the Introduction page, and
point the homepage's "GET STARTED" button at Quick Start rather than the
Introduction page. Separately, consider an equivalent walkthrough for the
binaries installation path, which has no comparable tutorial today.

## Completion criteria

Quick Start ends with a "Next steps" callout naming the Lightweight Deployment
walkthrough as the end-to-end tutorial, the Introduction page links to it, and
the homepage "GET STARTED" button leads to Quick Start.

## Related material

Related material in the current docs: the Quick Start category, the Lightweight
Deployment page, the Introduction page, `src/pages/index.js`.

This issue tracks recommended changes resulting from an analysis of the
Dragonfly documentation commissioned by CNCF. The analysis and supporting
documents are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/dragonfly`. See
[cncf/techdocs#335](https://github.com/cncf/techdocs/issues/335).

- [ ] To be filed in `dragonflyoss/d7y.io`
