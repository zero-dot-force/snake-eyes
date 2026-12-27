---
tag: ci-gate-testing
author: jay-flowers
category: pattern
created_at: 2026-12-27T23:00:36Z
identity: ci-gate-testing-20261227T230036-jay-flowers
tier: draft
as_of: "snake-eyes@bb6b21a77f17024da3d1db37295c6b66a75df232"
---

A required-check aggregation that demands exactly one of {success, skipped} per event class, with named-error branches and no catch-all pass, fails loud on every single-edit drift — the dangerous direction (silently merging past a failed gate) becomes unreachable without a compound edit; preserve that property when extending the truth table.
