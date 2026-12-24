---
tag: ci-cd
author: jay-flowers
category: pattern
created_at: 2026-12-24T21:39:48Z
identity: ci-cd-20261224T213948-jay-flowers
tier: draft
as_of: "zero-dot-force/snake-eyes@492e78d361977bca01a71b69a0663c8c292b22c2"
evidence:
  - "pr:zero-dot-force/snake-eyes#76"
  - ".github/workflows/release.yml"
---

When a release workflow's concurrency group queues rather than cancels concurrent dispatches, a dispatcher cannot tell its run apart — and the workflow_dispatch API returns no run ID, so the run name (`display_title`) is the only dispatcher-correlatable field. An optional random nonce echoed into `run-name` is the minimal correlation seam: zero permissions, no pipeline logic touched, no trusted-publisher impact. When the run-name format is also documented in the workflow header comment as a cross-system contract, treat the comment and the `run-name` expression as a co-change pair — nothing in CI can catch their drift.
