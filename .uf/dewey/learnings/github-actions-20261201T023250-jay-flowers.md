---
tag: github-actions
author: jay-flowers
category: pattern
created_at: 2026-12-01T02:32:50Z
identity: github-actions-20261201T023250-jay-flowers
tier: draft
as_of: "snake-eyes@f0dbfabf939fc73ceb74126c38e752b6d3c914ef"
evidence:
  - "zero-dot-force/snake-eyes#46"
---

A dependabot group scoped to first-party reusable-workflow pins, paired with an automerge workflow that rebase-merges patch/minor only after required checks pass, is the platform-native deduplication for multiple `uses:` pins of one shared upstream — GitHub Actions cannot share refs across workflow files, so group convergence replaces a shared constant.
