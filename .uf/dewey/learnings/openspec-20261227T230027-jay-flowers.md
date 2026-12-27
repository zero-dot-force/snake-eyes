---
tag: openspec
author: jay-flowers
category: gotcha
created_at: 2026-12-27T23:00:27Z
identity: openspec-20261227T230027-jay-flowers
tier: draft
as_of: "snake-eyes@bb6b21a77f17024da3d1db37295c6b66a75df232"
---

openspec's agent-driven sync applies a MODIFIED requirement body wholesale, so "Previously:" delta-review scaffolding lands in the spec of record unless stripped at archive time; a merged spec of record must carry current-state requirements only, or every future delta inherits the scaffolding and openspec validate keeps warning on requirement length.
