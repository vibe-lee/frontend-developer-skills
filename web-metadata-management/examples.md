# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-21. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Fix duplicate titles and descriptions across our product pages." | Yes | A metadata matrix and template-level change with rendered-page checks. |
| "Add canonical and Open Graph metadata to this article template." | Yes | A metadata matrix and template-level change with rendered-page checks. |
| "Add Product JSON-LD for rich results." | No | Handle the request directly or use a more relevant skill. |

## Safety example

Two localized product pages share a title. Fix their page metadata without pointing both canonical tags to one locale unless that matches the site's URL policy.

For a live run, record the client, date, observed activation, output artifact, and any correction.
