---
tag: ci-pinning
author: jay-flowers
category: pattern
created_at: 2026-12-01T02:32:45Z
identity: ci-pinning-20261201T023245-jay-flowers
tier: draft
as_of: "snake-eyes@f0dbfabf939fc73ceb74126c38e752b6d3c914ef"
evidence:
  - "zero-dot-force/snake-eyes#46"
---

A reusable-workflow pin bump cannot expand permissions beyond the caller's job-level permissions grant, so with workflow-level `permissions: {}` default-deny the supply-chain review narrows to what the new version does inside the unchanged envelope — and a green run of the same pinned commit in a sibling caller (main CI already pinning the same SHA, or a merge-ref run on the bump PR itself) is the strongest runtime evidence that the bump introduces no unseen behavior.
