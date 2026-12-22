# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-21. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Check this site release for accidental noindex and canonical changes." | Yes | A URL-level release matrix with blockers and post-deployment checks. |
| "Compare staging and production SEO signals for these templates." | Yes | A URL-level release matrix with blockers and post-deployment checks. |
| "Plan the database migration for this release." | No | Handle the request directly or use a more relevant skill. |

## Safety example

Staging has the correct canonical tag, but production redirects differently. Mark the release check unresolved until the production URL is inspected.

For a live run, record the client, date, observed activation, output artifact, and any correction.
