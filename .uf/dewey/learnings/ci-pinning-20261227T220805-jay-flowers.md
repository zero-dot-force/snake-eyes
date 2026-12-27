---
tag: ci-pinning
author: jay-flowers
category: pattern
created_at: 2026-12-27T22:08:05Z
identity: ci-pinning-20261227T220805-jay-flowers
tier: draft
as_of: "snake-eyes@0261a7ebb6020b01edeb7fbcf607f2a73e555467"
---

When a two-pin reusable-workflow contract (SHA-pinned `uses:` plus tag-pinned `with: version:`) gains a required aggregation check that runs the callee on the exact pin pair, the dependabot group exclusion and automerge guard become redundant for incompatible pairs and can be retired — but dependabot still advances only the `uses:` pin, so a compatible desync can auto-merge; record the accepted residual and the version-sync owner at transition time.
