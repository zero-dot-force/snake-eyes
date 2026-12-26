---
tag: ci-supply-chain
author: jay-flowers
category: gotcha
created_at: 2026-12-26T22:59:05Z
identity: ci-supply-chain-20261226T225905-jay-flowers
tier: draft
as_of: "snake-eyes@647b2229131536cb2adfff42a1de4bb806f788a0"
evidence:
  - "zero-dot-force/snake-eyes#115"
  - "dewey:.github/workflows/name-guard.yml"
  - "dewey:.github/workflows/dependabot-automerge.yml"
---

A Dependabot grouped-update PR of SHA-pinned first-party reusable workflows copies the upstream range's commit subjects verbatim into the PR body. When a quoted subject contains a name the consuming org's name-guard policy forbids in PR titles or bodies, the Name guard check fails on its PR-text leg while the diff and every tracked-file leg stay clean — and the base branch runs the same check green, so the failure is PR-caused. The guard is signal-only by recorded contract (workflow header: "a signal, not a required status check"), so neither it nor any required check holds the automerge; with every required check green, the approving review is the last gate and the review council is the effective enforcement point. Durable remedy: a maintainer edits the PR body to strip or redact the quoted subjects — the guard re-runs on pull_request edited — and the edit must be the PR's last write, because @dependabot rebase/recreate regenerate the body from the same upstream window and reintroduce the name; a regenerated bump for the same upstream tag reproduces the failure. Observed on snake-eyes PR #115 (ship v0.13.0→v0.14.1) and previously on a sibling repo's identical ship bump (v0.13.0→v0.14.0).
