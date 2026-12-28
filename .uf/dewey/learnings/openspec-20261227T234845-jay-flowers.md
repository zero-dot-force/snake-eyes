---
tag: openspec
author: jay-flowers
category: decision
created_at: 2026-12-27T23:48:45Z
identity: openspec-20261227T234845-jay-flowers
tier: draft
as_of: "snake-eyes@58d28e418229b29c10beaed7182ed2b27a975772"
---

When configuration work ships without its constitution-mandated spec artifact, snake-eyes' accepted remediation pattern (used for PR #84's structural-gate backfill and PR #123's require-structural-gate) is: land a complete OpenSpec change recording the shipped state, archive the superseded change and the new change in the same PR so the spec of record matches the shipped configuration, disclose the retroactive recording in the tasks file, and land any not-yet-shipped tasks in commits after the spec record — rather than reverting and re-landing spec-first.
