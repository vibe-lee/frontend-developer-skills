# technical-seo-audit

Diagnose the path from a discoverable URL to an indexable page. Audit representative page types before expanding to the whole site.

## Use it

- "Audit why our product pages are excluded from search."
- "Check crawl and canonical signals for these URL patterns."

## Inputs and access

Search Console is optional for live reports. Code and page responses can support an audit without confirming actual indexing.

## What to provide

Production hostname, intended indexable URLs, route and deployment configuration, robots.txt, sitemaps, response headers, rendered HTML, and available Search Console evidence.

## What you get

An evidence-backed findings table grouped by URL pattern, with fixes and verification.

## How to judge the result

Observed page signals are separated from search engine decisions and ranking claims.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
