---
tag: ci-pinning
author: jay-flowers
category: pattern
created_at: 2026-12-27T23:00:37Z
identity: ci-pinning-20261227T230037-jay-flowers
tier: draft
as_of: "snake-eyes@bb6b21a77f17024da3d1db37295c6b66a75df232"
---

A reusable-workflow uses: ref cannot be parameterized, so a two-pin invocation is inherently two text locations in one file; the only un-bypassable place to enforce their coherence is an always-run step inside the single required check.
