---
tag: governance
author: jay-flowers
category: context
created_at: 2026-12-24T21:39:49Z
identity: governance-20261224T213949-jay-flowers
tier: draft
as_of: "zero-dot-force/snake-eyes@492e78d361977bca01a71b69a0663c8c292b22c2"
evidence:
  - "pr:zero-dot-force/snake-eyes#76"
  - ".specify/memory/constitution.md"
  - "openspec/changes/name-guard"
---

In this repo, `.github/workflows/*` files are constitution "configuration": behavior-altering workflow changes require a preceding OpenSpec change (proposal, design, tasks at minimum), and the Spec-First exemption list is closed (constitution amendments, typo/comment-only fixes that do not alter behavior, emergency hotfixes). `openspec/changes/name-guard` is the established template for recording a workflow-only change. Record the change ideally before merge, not retroactively.
