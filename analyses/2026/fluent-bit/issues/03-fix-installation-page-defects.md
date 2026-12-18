---
title: 'Fix defects in the installation and local testing pages'
labels: [bug]
repo: https://github.com/fluent/fluent-bit-docs/issues
---

<!-- cSpell:ignore dockershim -->

## Description

A spot-check of the pages that new users read first found these defects:

- [Ubuntu](https://docs.fluentbit.io/manual/installation/downloads/linux/ubuntu):
  - The codename example is "`focal` for Ubuntu 20.04", but 20.04 isn't in the
    supported list (22.04, 24.04, 26.04).
  - The step "Instruct `systemd` to enable the service" runs `systemctl start`,
    so the service doesn't start at boot.
  - The sample `systemctl status` output is from 2016, in a Spanish locale, and
    references `fluent-bit.conf`.
- [Kubernetes](https://docs.fluentbit.io/manual/installation/downloads/kubernetes):
  the Windows section uses the image `my-repo/fluent-bit:1.8.4`, Docker log
  paths from before dockershim was removed, and the phrase "v1.5.0 and later".
- [Running a logging pipeline locally](https://docs.fluentbit.io/manual/local-testing/logging-pipeline):
  - The Compose file uses the obsolete `version: "3.7"` key, an unpinned
    `fluent/fluent-bit` image, and `elasticsearch:7.17.6`.
  - It mounts only `fluent-bit.conf`, so the YAML tab doesn't work as written.
  - "how they handles" should be "how they handle".
- [Configure Fluent Bit](https://docs.fluentbit.io/manual/administration/configuring-fluent-bit):
  the Podman example uses `-rm` instead of `--rm`.

These errors make the first commands a reader copies fail or behave differently
from what the page says.

While editing these pages, add a prerequisites list and a "Next steps" section
to each installation page.

## Completion criteria

Each listed defect is fixed on `master` and backported to the current release
branch, and each installation page lists prerequisites and next steps.

## Related material

This issue tracks recommended changes resulting from an analysis of the Fluent
Bit documentation commissioned by CNCF. The analysis and supporting documents
are here: https://github.com/cncf/techdocs/tree/main/analyses under
`2026/fluent-bit`. See
[cncf/techdocs#482](https://github.com/cncf/techdocs/issues/482).

- [ ] To be filed in `fluent/fluent-bit-docs`
