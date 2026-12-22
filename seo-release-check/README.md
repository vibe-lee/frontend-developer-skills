# seo-release-check

Compare intended search signals with candidate and deployed responses for representative URL patterns.

## Use it

- "Check this site release for accidental noindex and canonical changes."
- "Compare staging and production SEO signals for these templates."

## Inputs and access

No MCP is required. Search Console and deployment access add live evidence; otherwise provide URLs and page responses.

## What to provide

Release diff, affected routes and templates, current and candidate environments, sitemap and robots output, redirect rules, and expected public URLs.

## What you get

A URL-level release matrix with blockers and post-deployment checks.

## How to judge the result

Each pass or blocker cites an observed URL and environment.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
