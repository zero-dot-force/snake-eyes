---
tag: scaffold-adaptation
author: jay-flowers
category: gotcha
created_at: 2026-12-26T17:50:28Z
identity: scaffold-adaptation-20261226T175028-jay-flowers
tier: draft
as_of: "snake-eyes@85d6b052f075ceafc643d02ebc2ecaf9c31f691f"
evidence:
  - "session:ses_d4c958825ffeOcuq1uFrHbwYkH"
---

When a scaffold emits multiple agents that share one storage tag or payload contract, review the writers and readers pairwise before merge — the same tag can hide two incompatible schemas, and the mismatch detonates silently in the delegation path (writer agent → reader agent) where no test ever runs.
