---
name: web-performance-seo
description: Investigate website performance affecting user experience and search-facing page quality. Use when asked to improve Core Web Vitals or diagnose slow loading, interaction, or layout shifts.
---

# web-performance-seo

Measure representative page behavior before changing it. Keep search goals tied to user experience.

## Inputs

Affected URL patterns, device and network targets, field reports, lab traces, page source, and recent changes.

## Workflow

1. Identify the affected template and journey; compare field and lab evidence without merging unlike measurements.
2. Select the metric with the strongest user impact and inspect server, asset, rendering, interaction, or layout work.
3. Form a page-specific hypothesis and make the smallest change that addresses the measured contributor.
4. Remeasure under comparable conditions and verify content, accessibility, and interaction still work.
5. Report baseline, change, after measurement, variance, and untested variants.

## Decision checks

- Do not claim search ranking improvement from a local performance change.
- Explain field and lab disagreement rather than averaging them.
- A fast broken or empty page is not an improvement.

## Safety rule

Reject a speed change that removes required content, accessibility behavior, or user-visible functionality.

## Output and connections

Return a metric-specific diagnosis, before-and-after evidence, and follow-up. Monitoring access is optional; supplied traces or local tools can suffice. Use current [Web Vitals guidance](https://web.dev/articles/vitals) for metric definitions.
