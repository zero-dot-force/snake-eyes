---
tag: github-actions
author: jay-flowers
category: pattern
created_at: 2026-12-27T22:08:08Z
identity: github-actions-20261227T220808-jay-flowers
tier: draft
as_of: "snake-eyes@0261a7ebb6020b01edeb7fbcf607f2a73e555467"
---

Folding a standalone reusable-workflow caller into the consumer ci.yml preserves the check-run name only when the job id and the callee's job name are kept identical, which keeps required-check and branch-protection references stable across the deletion.
