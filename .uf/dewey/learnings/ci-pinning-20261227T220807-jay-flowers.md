---
tag: ci-pinning
author: jay-flowers
category: pattern
created_at: 2026-12-27T22:08:07Z
identity: ci-pinning-20261227T220807-jay-flowers
tier: draft
as_of: "snake-eyes@0261a7ebb6020b01edeb7fbcf607f2a73e555467"
---

A maintenance rule enforced by configuration (a dependabot exclusion plus an automerge guard keeping a reusable-workflow pin pair aligned) must be re-documented wherever it is removed — deleting both the enforcement and its comment leaves the stated invariant ("two pins, moved together") with no mechanism and no forward story for the next unattended bump, since dependabot advances `uses:` and never the `with: version:` input.
