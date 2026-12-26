---
tag: dewey
author: jay-flowers
category: reference
created_at: 2026-12-26T16:47:38Z
identity: dewey-20261226T164738-jay-flowers
tier: draft
as_of: "snake-eyes@018302429ddfaf4baf948ea2c9ce0c28f901f8ff"
---

dewey_store_learning accepts categories decision|pattern|gotcha|context|reference only — values like "metric-snapshot" are invalid. Dewey has no storage-layer dedup key (agents must own dedup via search-before-store), and snapshot removal is available via dewey_delete_page on the stored learning page, so retention policies should name that path or declare themselves report-only.
