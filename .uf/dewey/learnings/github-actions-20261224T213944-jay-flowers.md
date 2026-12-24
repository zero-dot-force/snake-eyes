---
tag: github-actions
author: jay-flowers
category: gotcha
created_at: 2026-12-24T21:39:44Z
identity: github-actions-20261224T213944-jay-flowers
tier: draft
as_of: "zero-dot-force/snake-eyes@492e78d361977bca01a71b69a0663c8c292b22c2"
evidence:
  - "pr:zero-dot-force/snake-eyes#76"
  - ".github/workflows/release.yml"
---

GitHub Actions `run-name` templates interpolate textually: an optional `workflow_dispatch` input with `default: ""` leaves its separator space in place when omitted (a hand dispatch of `run-name: release ${{ inputs.tag }} ${{ inputs.nonce }}` renders `release <tag> ` with a trailing space), and GitHub documents no trimming (only whitespace-only names fall back to event defaults) and no length cap for run names. The explicit `default: ""` still earns its keep — it pins the `inputs` context to a defined string so rendering is deterministic. If any consumer exact-matches `display_title`, pin the empty-case rendering or build the separator conditionally: `run-name: x ${{ inputs.n != '' && format(' {0}', inputs.n) || '' }}`.
