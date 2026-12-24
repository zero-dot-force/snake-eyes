---
tag: github-actions-security
author: jay-flowers
category: pattern
created_at: 2026-12-24T21:39:46Z
identity: github-actions-security-20261224T213946-jay-flowers
tier: draft
as_of: "zero-dot-force/snake-eyes@492e78d361977bca01a71b69a0663c8c292b22c2"
evidence:
  - "pr:zero-dot-force/snake-eyes#76"
  - ".github/workflows/release.yml"
---

GitHub Actions `run-name` interpolates `inputs.*` as literal data — expressions inside input values are never re-evaluated — so a display-only input has cosmetic blast radius (no shell/template context, no exfiltration path). But any run-matching keyed on the run name relies on a public, forgeable, non-unique string: treat the run name as a locator, never an authenticator; key deployment approvals on the dispatching actor, tag, and commit SHA, and warn approvers in the workflow's own documentation.
