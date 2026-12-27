---
tag: ci-security
author: jay-flowers
category: pattern
created_at: 2026-12-27T22:08:04Z
identity: ci-security-20261227T220804-jay-flowers
tier: draft
as_of: "snake-eyes@0261a7ebb6020b01edeb7fbcf607f2a73e555467"
---

A reusable-workflow job's fork-PR exposure is bounded by what the caller controls — job-level `permissions` scoped tight and omitting the `secrets:` key — because GitHub forces the fork-PR token read-only; callee-internal hardening claims (persist-credentials, sanitized env, checksum verification) are unverifiable from the caller repo and should be audited as defense-in-depth, anchoring the verdict on caller-side bounds.
