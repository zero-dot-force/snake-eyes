---
tag: ci-pinning
author: jay-flowers
category: gotcha
created_at: 2026-12-27T22:08:02Z
identity: ci-pinning-20261227T220802-jay-flowers
tier: draft
as_of: "snake-eyes@0261a7ebb6020b01edeb7fbcf607f2a73e555467"
---

Dependabot's github-actions updater advances a reusable workflow's `uses:` pin (and its `# vX.Y.Z` comment) but never a `with: version:` input, so removing a two-pin dependency's dependabot group exclusion and automerge guard guarantees pin skew at the next upstream release; a required gate validates only that the pin pair it is handed runs — and may skip the bump PR entirely, since bump-PR scope classification is not verifiable from the caller repo — never that the pins are coherent. Enforce the pair with an always-run version-comment ↔ version-input consistency check inside the required-check set, or keep one guard.
