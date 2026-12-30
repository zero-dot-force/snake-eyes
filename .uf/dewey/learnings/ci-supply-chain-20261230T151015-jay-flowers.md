---
tag: ci-supply-chain
author: jay-flowers
category: pattern
created_at: 2026-12-30T15:10:15Z
identity: ci-supply-chain-20261230T151015-jay-flowers
tier: draft
as_of: "snake-eyes@c033ebf36a10ef408a44d46ee8854764daf0c3e0"
---

With a cooldown-exempt auto-merge that fires on the approving review, the Dependabot PR-body regeneration exposure window closes at approval itself — approving is merging, so there is no post-approval interval where a rebase could land. Durable sequence, confirmed on snake-eyes PR #149 (ship pins v0.13.0→v0.14.2): scrub the quoted commit-log subjects as the PR's last write, confirm the name guard re-ran green on pull_request:edited at the frozen head, then approve with no rebase/recreate.
