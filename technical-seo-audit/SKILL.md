---
name: technical-seo-audit
description: Audit technical search discoverability for a website. Use when asked why pages are not crawled or indexed, or to review canonicals, redirects, robots rules, sitemaps, and page signals.
---

# technical-seo-audit

Diagnose the path from a discoverable URL to an indexable page. Audit representative page types before expanding to the whole site.

## Inputs

Production hostname, intended indexable URLs, route and deployment configuration, robots.txt, sitemaps, response headers, rendered HTML, and available Search Console evidence.

## Workflow

1. Group URLs by template and intent; sample important pages, filtered variants, and reported problem URLs.
2. Inspect status and redirects, crawl restrictions, rendered content, canonical signals, sitemap inclusion, and internal links for each sample.
3. Find conflicting signals and explain the effect on the affected URL pattern, using live responses where possible.
4. Prioritize fixes by affected pages, importance, and confidence. Change code only when requested, then verify the deployed response.
5. Separate observed page signals from search engine reports; do not claim actual indexing from a local audit.

## Decision checks

- A canonical is a preference signal; do not promise that a search engine will select it.
- Check whether noindex or crawl blocking is intentional before changing it.
- Distinguish indexing eligibility, actual indexing, and search traffic.

## Safety rule

Verify the intended visibility of private, duplicate, and staging pages before recommending removal of robots or noindex controls.

## Output and connections

Return a URL-pattern findings table with evidence, cause, priority, fix, and verification. Search Console access is optional for live indexing reports; otherwise use supplied exports and page responses. Follow [Google Search Central](https://developers.google.com/search/docs/fundamentals/seo-starter-guide) and its [canonical guidance](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls).
