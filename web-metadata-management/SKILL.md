---
name: web-metadata-management
description: Maintain page-level website metadata for search and social sharing. Use when asked to fix titles, descriptions, canonical URLs, Open Graph tags, or social previews across page templates.
---

# web-metadata-management

Make page metadata reflect the rendered content and URL identity. Work from templates and real page examples rather than writing one generic tag set.

## Inputs

Affected routes, page content, current HTML head, framework metadata API, canonical URL policy, locale variants, and social preview requirements.

## Workflow

1. Inventory metadata produced by representative page templates and identify missing, duplicated, stale, or conflicting values.
2. Define a source for each title, description, canonical URL, image, and social tag. Handle defaults and dynamic content explicitly.
3. Implement at the project’s metadata source of truth, accounting for server rendering, URL parameters, localization, and missing content.
4. Inspect rendered HTML and social preview behavior where tools are available; verify canonical URLs resolve as intended.
5. Report changed templates, sample before-and-after tags, validation, and pages still requiring manual content.

## Decision checks

- A meta description may influence a snippet but does not force search engines to display it.
- Do not point distinct canonical pages to one URL merely to remove duplication.
- Keep social preview images and descriptions aligned with the actual page.

## Safety rule

Do not collapse distinct pages onto one canonical URL solely to clear duplicate-title or duplicate-description reports.

## Output and connections

Return a page-template metadata matrix, code change or mapping, and rendered validation. No external service is required; a browser or social preview tool is optional. In chat, use supplied HTML and page content. Consult [Google's snippet guidance](https://developers.google.com/search/docs/appearance/snippet) and [canonical guidance](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls) for current search behavior.
