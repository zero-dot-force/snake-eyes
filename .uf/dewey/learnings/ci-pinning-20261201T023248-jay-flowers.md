---
tag: ci-pinning
author: jay-flowers
category: gotcha
created_at: 2026-12-01T02:32:48Z
identity: ci-pinning-20261201T023248-jay-flowers
tier: draft
as_of: "snake-eyes@f0dbfabf939fc73ceb74126c38e752b6d3c914ef"
evidence:
  - "zero-dot-force/snake-eyes#46"
---

A pull_request-triggered caller of a SHA-pinned reusable workflow executes the PR merge-ref copy on same-repo Dependabot PRs, so a passing check from that caller on a Dependabot pin-bump PR is genuine pre-merge runtime evidence of the NEW pin (the callee accepted the call under the caller's unchanged permissions and inputs) — only pull_request_target-style callers execute the base-branch copy.
