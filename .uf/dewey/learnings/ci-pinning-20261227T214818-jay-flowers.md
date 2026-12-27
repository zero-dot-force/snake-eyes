---
tag: ci-pinning
author: jay-flowers
category: decision
created_at: 2026-12-27T21:48:18Z
identity: ci-pinning-20261227T214818-jay-flowers
tier: draft
as_of: "snake-eyes@0261a7ebb6020b01edeb7fbcf607f2a73e555467"
---

A reusable-workflow caller with a `uses:` commit-SHA pin plus a tag-pinned `with: version:` input has a standing dependabot hazard: dependabot bumps only the SHA, never the `with:` input, so every release recreates the desync risk. The group-exclusion and automerge-guard protections for such a pair are permanent policy, not move-plan scaffolding bounded to the first coordinated move. Write their comments as standing rationale from the start, and when the tracked move completes, close the tracker with the keep-decision recorded — never leave checklist items instructing a future maintainer to remove protections the policy intends to keep, and amend any "until the pins move" spec phrasing so the archived record matches the standing guards.
