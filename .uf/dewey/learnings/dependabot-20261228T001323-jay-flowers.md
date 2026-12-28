---
tag: dependabot
author: jay-flowers
category: gotcha
created_at: 2026-12-28T00:13:23Z
identity: dependabot-20261228T001323-jay-flowers
tier: draft
as_of: "snake-eyes@f820f39b4ac9ef851e503cbce2db62c2b6dabad8"
evidence:
  - "zero-dot-force/snake-eyes#115"
  - ".github/workflows/name-guard.yml"
  - ".github/workflows/dependabot-automerge.yml"
---

Dependabot regenerates a grouped-update PR's body on every branch write (recreate/rebase), re-embedding the quoted upstream commit subjects each time, so a PR-body name-guard failure on such a PR is chronic until dependabot's writes stop. A redaction edit is durable only at a frozen head, and a byte-identical re-review alone cannot clear the finding — it must check the post-write evidence (the guard re-run on pull_request:edited). Durable fix ordering, validated across three consecutive writes on snake-eyes PR #115: confirm dependabot's final write, edit the body to strip the quoted subjects, let the signal-only guard re-run green on pull_request:edited, then approve — and never regenerate the branch afterward.
