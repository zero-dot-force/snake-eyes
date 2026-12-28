---
tag: ci-pinning
author: jay-flowers
category: pattern
created_at: 2026-12-28T00:13:27Z
identity: ci-pinning-20261228T001327-jay-flowers
tier: draft
as_of: "snake-eyes@f820f39b4ac9ef851e503cbce2db62c2b6dabad8"
evidence:
  - "zero-dot-force/snake-eyes#115"
  - ".github/workflows/ci.yml"
  - ".github/workflows/dependabot-automerge.yml"
  - ".github/workflows/release.yml"
---

Classify a grouped reusable-workflow pin bump's residual risk per callee, not per group: callees that run in the bump PR's own CI at the new pin (pull_request-triggered callers like pr-scope.yml and deps-automerge.yml) carry direct pre-merge runtime evidence, while dispatch-only callees (tag-release.yml) carry only actionlint input-contract validation plus GitHub's dispatch-time fail-fast input validation, with a one-line pin revert as recovery.
