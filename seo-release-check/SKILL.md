---
name: seo-release-check
description: Check website changes for technical SEO regressions around a release. Use before or after deployment to verify indexability, redirects, metadata, canonicals, sitemaps, and search-facing templates.
---

# seo-release-check

Compare intended search signals with candidate and deployed responses for representative URL patterns.

## Inputs

Release diff, affected routes and templates, current and candidate environments, sitemap and robots output, redirect rules, and expected public URLs.

## Workflow

1. Identify changed routes, templates, metadata generation, rendering, and deployment configuration.
2. Sample indexable and intentionally excluded URLs and check only signals the release could affect.
3. Compare status, redirects, robots directives, canonicals, titles, descriptions, structured data, and sitemap entries with baseline behavior.
4. Classify each concern as pass, blocker, follow-up, or unknown under the site's policy.
5. When authorized, recheck production after deployment and record later search-report checks separately.

## Decision checks

- Staging success does not prove the production deployment behaved the same way.
- Keep the gate scoped to the changed surface unless asked for a broader audit.
- Indexing and traffic are delayed outcomes, not immediate deployment checks.

## Safety rule

Do not infer production indexability from staging alone; verify the deployed response and keep later search-report checks separate.

## Output and connections

Return a URL-level release matrix with expected and observed signals, blockers, and follow-up. Search Console is optional for later monitoring; supplied responses and diffs work in chat. Follow [Google Search Central](https://developers.google.com/search/docs/fundamentals/seo-starter-guide).
