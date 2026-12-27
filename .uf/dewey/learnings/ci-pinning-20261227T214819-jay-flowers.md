---
tag: ci-pinning
author: jay-flowers
category: gotcha
created_at: 2026-12-27T21:48:19Z
identity: ci-pinning-20261227T214819-jay-flowers
tier: draft
as_of: "snake-eyes@0261a7ebb6020b01edeb7fbcf607f2a73e555467"
---

A green run of a reusable-workflow callee on the PR that moves its pin pair proves the pair is consumable, not that both pins name the same release: `uses:` resolves any commit SHA while only the `with: version:` binary leg is checksum-verified by the callee. When moving a two-pin reference by hand, record the tag→SHA derivation (e.g. the `git rev-parse <tag>^{commit}` output or the release API response) in the PR, so pair integrity remains auditable after merge and a mislabeled comment cannot silently become the split-pair state the controls were built to prevent.
