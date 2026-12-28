---
tag: ci-cd
author: jay-flowers
category: pattern
created_at: 2026-12-27T23:48:43Z
identity: ci-cd-20261227T234843-jay-flowers
tier: draft
as_of: "snake-eyes@58d28e418229b29c10beaed7182ed2b27a975772"
---

When a required aggregation check validates configuration by regex over its own workflow file, keep both halves of the invariant equally robust — an indentation-agnostic `uses:` match paired with an indentation-exact, file-global `version:` match is an asymmetry that reddens merge on innocent refactors. Scope file-global patterns to the job block; the count-anchored fail-closed design (exactly-one-match or red) is the property to preserve when tightening.
