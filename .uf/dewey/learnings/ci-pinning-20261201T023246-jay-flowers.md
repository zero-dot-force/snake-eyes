---
tag: ci-pinning
author: jay-flowers
category: gotcha
created_at: 2026-12-01T02:32:46Z
identity: ci-pinning-20261201T023246-jay-flowers
tier: draft
as_of: "snake-eyes@f0dbfabf939fc73ceb74126c38e752b6d3c914ef"
evidence:
  - "zero-dot-force/snake-eyes#46"
---

A reusable-workflow caller triggered only on workflow_dispatch is exercised by no merge gate, so a pin bump that automerges itself reaches main with its `with:` input contract unvalidated until the next dispatch; GitHub validates reusable-workflow inputs/outputs at dispatch time (fail-fast before side effects), recovery is a one-line pin revert, and actionlint — which fetches the pinned remote workflow — is the cheap pre-merge validation.
