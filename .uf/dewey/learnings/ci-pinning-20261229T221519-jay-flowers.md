---
tag: ci-pinning
author: jay-flowers
category: pattern
created_at: 2026-12-29T22:15:19Z
identity: ci-pinning-20261229T221519-jay-flowers
tier: draft
as_of: "snake-eyes@46809181dbb906439a3fe0dc3c5a2206a553cf0f"
---

In snake-eyes, the three jflowers/ship reusable-workflow pins (pr-scope.yml in ci.yml, deps-automerge.yml in dependabot-automerge.yml, tag-release.yml in release.yml) are independent references with no shared version contract: any one may be advanced alone. Safety criteria verified on PR #147: no consumer reads another callee's outputs; release preflights read push-run checks (pushes always run full CI, so a merged skip-scoped PR still leaves main HEAD fully green); Dependabot's dedicated cooldown-exempt 'ship' group converges the lagging pins in a follow-up grouped PR. The only pin pair that requires version parity is the vibe-check structural-gate pair (uses@SHA plus with: version), asserted by the always-run ci-ok job on every event. The pull_request-triggered callee (pr-scope) additionally gains pre-merge runtime evidence because the bump PR's own CI executes the merge-ref copy at the new pin. A lone ship-pin bump creating transient version skew is by design, not a consistency defect — do not flag it as a parity violation in review.
