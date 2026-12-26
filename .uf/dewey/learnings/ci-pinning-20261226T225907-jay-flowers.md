---
tag: ci-pinning
author: jay-flowers
category: pattern
created_at: 2026-12-26T22:59:07Z
identity: ci-pinning-20261226T225907-jay-flowers
tier: draft
as_of: "snake-eyes@647b2229131536cb2adfff42a1de4bb806f788a0"
evidence:
  - "zero-dot-force/snake-eyes#115"
  - "dewey:.github/workflows/release.yml"
---

A release gate that consumes ci_checks as required-green check-run names (jflowers/ship tag-release preflight) enforces coverage gates transitively: naming a matrix leg such as "test (3.11)" requires green on every step inside that job, including per-module coverage gates that live only in ci.yml — so a pin bump to the gate workflow preserves release-time coverage enforcement whenever the with: ci_checks: line is unchanged and the named check runs still exist on head. Upstream v0.14.x gate changes split by caller posture: commit-selection changes (release the newest green commit; refuse a HEAD whose checks are running or never ran) tighten every caller, while judgment-path changes for callers that pass no ci_checks (not counting an unacquired macOS job as failed) never apply to callers that do. Actionlint (which fetches the pinned remote workflow) validates the reusable-workflow input contract pre-merge and exits 0 on a clean bump.
