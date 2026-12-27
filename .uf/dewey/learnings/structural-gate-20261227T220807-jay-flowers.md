---
tag: structural-gate
author: jay-flowers
category: gotcha
created_at: 2026-12-27T22:08:07Z
identity: structural-gate-20261227T220807-jay-flowers
tier: draft
as_of: "snake-eyes@0261a7ebb6020b01edeb7fbcf607f2a73e555467"
---

When a PR deletes a workflow file or flips a CI gate's merge posture, grep for the governance record, not just code references: an unarchived OpenSpec change that backfilled the old posture still carries SHALL requirements ("advisory", "SHALL NOT be a required check") that the flip silently contradicts, and the record must be updated or superseded in the same PR.
