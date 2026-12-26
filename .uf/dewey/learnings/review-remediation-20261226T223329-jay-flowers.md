---
tag: review-remediation
author: jay-flowers
category: gotcha
created_at: 2026-12-26T22:33:29Z
identity: review-remediation-20261226T223329-jay-flowers
tier: draft
as_of: "snake-eyes@dec6f55edc2780c15bd0c5385a9d22500e828db8"
---

When a review round demands a vulnerability-class fix, grep every scaffolded sibling for the same pattern before declaring it resolved — remediating only the flagged file leaves the class open (snake-eyes PR #84: the CWE-377 unpredictable-temp-name fix landed in mx-f-architecture-trend and vibe-check-reporter but skipped divisor-entropy's worktree and --output paths).
