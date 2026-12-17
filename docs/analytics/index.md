---
title: Analytics
---

<!-- cSpell:ignore Cloudflare Docusaurus Matomo PII Scarf Umami -->

# Analytics

CNCF projects can choose an analytics platform based on their privacy goals,
hosting setup, and reporting needs. Avoid enabling default tracking scripts
without documenting what data is collected and how contributors can access it.

## Available platforms

The following analytics options are commonly used across CNCF and open-source
project websites:

- **[Google Analytics 4 (GA4)][ga4]**: CNCF manages a shared **CNCF Projects**
  Google Analytics account for hosted projects (see onboarding steps below).
  Useful when projects want standard traffic, search, and acquisition reports
  managed under CNCF ownership.
- **[Plausible Analytics][plausible]**: Privacy-focused, lightweight web
  analytics that works without cookies. Well suited for project documentation
  sites that want aggregate traffic metrics with minimal script overhead.
- **[Umami][]**: Open-source, privacy-focused web analytics supporting simple
  page-view and event tracking without cookies. Suitable for self-hosting or
  managed cloud deployments.
- **[Matomo][]**: Open-source analytics platform offering self-hosted and cloud
  options with granular privacy controls and optional cookie-less tracking.
- **[Cloudflare Web Analytics][cloudflare]**: Privacy-first client-side or
  edge analytics for sites already served through Cloudflare.
- **[Scarf][]**: Package and documentation telemetry focused on open-source
  artifact downloads and project usage trends rather than general web browsing.

## Broad guidelines

When selecting or configuring analytics for a CNCF project website:

- **Prefer privacy-preserving defaults**: Choose cookie-less, aggregate, or
  anonymized tracking whenever possible, and avoid collecting personally
  identifiable information (PII).
- **Use CNCF-managed or project-owned accounts**: Keep analytics properties
  under CNCF or official project governance accounts rather than personal
  contributor accounts so access survives maintainer transitions.
- **Document what is enabled**: Note the active analytics tool and privacy
  configuration in the project repository or website privacy policy, especially
  if cookies or consent banners are required.
- **Check generator support**: Confirm how your static site generator integrates
  the chosen provider (for example, [Docsy][], Docusaurus, or Hugo templates)
  before adding custom scripts.

## Google Analytics

- [CNCF sandbox][] projects currently onboarding, should open a [Service Desk][]
  ticket to either:
  - Request a transfer of their existing GA properties to the **CNCF Projects**
    Google Analytics account. The first step is to make projects@cncf.io and
    Administrator of their existing GA account.
  - Request the creation of a new analytics property.
- For instructions on how to setup [Google Analytics 4 (GA4)][ga4] for your
  [Docsy][]-based website, see [Adding Analytics][].

> **Archived instructions**: for details on how to migrate from Universal
> Analytics to GA4, see
> [Migrating Universal to Google Analytics 4](ua-to-ga4.md).

[adding analytics]:
  https://www.docsy.dev/docs/content/feedback/#adding-analytics
[cloudflare]: https://www.cloudflare.com/web-analytics/
[CNCF sandbox]: https://github.com/cncf/sandbox
[docsy]: https://www.docsy.dev
[ga4]: https://support.google.com/analytics/answer/10089681
[matomo]: https://matomo.org/
[plausible]: https://plausible.io/
[scarf]: https://about.scarf.sh/
[service desk]: https://github.com/cncf/servicedesk
[umami]: https://umami.is/
