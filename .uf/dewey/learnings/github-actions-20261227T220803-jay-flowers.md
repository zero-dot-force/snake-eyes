---
tag: github-actions
author: jay-flowers
category: gotcha
created_at: 2026-12-27T22:08:03Z
identity: github-actions-20261227T220803-jay-flowers
tier: draft
as_of: "snake-eyes@0261a7ebb6020b01edeb7fbcf607f2a73e555467"
---

A reusable-workflow call job (`uses:` at job level) cannot carry `timeout-minutes`, so a required check that needs one inherits the callee's internal timeout or GitHub's 360-minute default; before making such a call a hard merge dependency, verify the callee's job timeouts at the pinned SHA and record the runtime bound (and the concurrency re-push unwedge path) in the caller's external-chain documentation.
