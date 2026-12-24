---
tag: governance
author: jay-flowers
category: pattern
created_at: 2026-12-24T22:11:30Z
identity: governance-20261224T221130-jay-flowers
tier: draft
as_of: "zero-dot-force/snake-eyes@389de0982db9ced9489b99606cdc48432d24cd23"
evidence:
  - "pr:zero-dot-force/snake-eyes#76"
  - "openspec/changes/release-run-nonce"
---

A retroactive spec backfill resolves a Spec-First violation only when the artifacts name the violation itself and record the shipped behavior exactly — warts, trust boundaries, and deferred follow-ups included — rather than the PR's idealized description of it. Tasks honestly marked "recorded here retroactively" and a design record that admits as-shipped defects (e.g., an omitted-input trailing space in a run-name template) turn the backfill into remediation; a record that hides the ordering looks like laundering, not remediation.
