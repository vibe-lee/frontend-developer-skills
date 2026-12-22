---
name: structured-data-implementation
description: Implement or repair structured data on website pages. Use when asked to add JSON-LD, Schema.org markup, or eligible rich-result data that matches visible page content.
---

# structured-data-implementation

Add structured data for facts the page actually presents and validate the rendered result.

## Inputs

Representative pages, content model, existing markup, templates, and target search feature.

## Workflow

1. Choose the page type and structured-data type from current feature documentation.
2. Map every property to a stable content source; do not invent ratings, prices, authors, or availability.
3. Implement markup in the right template with framework-appropriate escaping and URL construction.
4. Validate syntax and feature eligibility with available tooling; inspect rendered HTML, not only templates.
5. Document content mapping, validation results, unsupported variants, and deployment checks.

## Decision checks

- Valid Schema.org syntax does not guarantee a rich result.
- Keep markup synchronized with visible page content and avoid conflicting duplicate entities.
- Mark eligibility unverified if current feature requirements cannot be checked.

## Safety rule

Do not create review, rating, price, or availability markup from invented values or content absent from the visible page.

## Output and connections

Return markup or a precise mapping, validation evidence, and remaining unknowns. No service is required locally; a reachable deployment helps with live URL tests. Check [Google structured data guidance](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data) and feature-specific documentation.
