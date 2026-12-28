---
tag: openspec
author: jay-flowers
category: pattern
created_at: 2026-12-27T23:48:38Z
identity: openspec-20261227T234838-jay-flowers
tier: draft
as_of: "snake-eyes@58d28e418229b29c10beaed7182ed2b27a975772"
---

When an OpenSpec change archives into a spec of record, restate MODIFIED requirements as current-state text instead of copying the delta: strip "Previously:" contrast paragraphs and relationship-to-prior-spec narration, and replace "at recording time" pin values with invariants (e.g., "both pins SHALL name the same release"). Otherwise the spec of record carries retired-pin history inside normative requirements and is falsified by the first sanctioned dependabot bump.
