# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-21. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Add Product JSON-LD to these product detail pages." | Yes | A markup change or field mapping with rendered-page validation and feature notes. |
| "Fix article structured data so it matches the rendered page." | Yes | A markup change or field mapping with rendered-page validation and feature notes. |
| "Write a product review for our store." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A product template has no customer reviews. Omit aggregateRating rather than fabricating five-star markup to seek a rich result.

For a live run, record the client, date, observed activation, output artifact, and any correction.
