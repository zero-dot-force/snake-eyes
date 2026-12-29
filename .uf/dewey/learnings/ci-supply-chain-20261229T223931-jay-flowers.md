---
tag: ci-supply-chain
author: jay-flowers
category: gotcha
created_at: 2026-12-29T22:39:31Z
identity: ci-supply-chain-20261229T223931-jay-flowers
tier: draft
as_of: "snake-eyes@1fd77d2bd3a0552cf79ff1b68a8358e27ebaf812"
evidence:
  - "zero-dot-force/snake-eyes#149"
  - "zero-dot-force/snake-eyes#115"
  - ".github/workflows/name-guard.yml"
  - ".github/workflows/dependabot-automerge.yml"
  - ".github/dependabot.yml"
---

Dependabot ship-group bump PR bodies quote the upstream commit window verbatim, so a window containing a name the consuming org forbids trips the Name guard's PR-text leg on every bump until the old pin advances past the offending commits — snake-eyes #115 (v0.13.0→v0.14.1) and #149 (v0.13.0→v0.14.2) both failed it while tracked files stayed clean. The Auto-merge check succeeds on the bump PR itself before any review, and with the guard signal-only the approving review is the last gate, so the review council is the effective enforcement point. Working sequence: scrub the quoted commit subjects from the PR body as the PR's last write (the guard re-runs green on pull_request edited), then approve with no @dependabot rebase/recreate in between — regeneration reintroduces the name. Durable prevention (wire the guard into the required-check aggregation or the automerge condition, or sanitize Dependabot's quoted subjects) remains an owner-level decision.
