# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-21. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Audit why our product pages are excluded from search." | Yes | An evidence-backed findings table grouped by URL pattern, with fixes and verification. |
| "Check crawl and canonical signals for these URL patterns." | Yes | An evidence-backed findings table grouped by URL pattern, with fixes and verification. |
| "Write marketing copy for a new product page." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A staging site is blocked by robots.txt. Keep the block unless the user confirms that the hostname should be public and indexable.

For a live run, record the client, date, observed activation, output artifact, and any correction.
