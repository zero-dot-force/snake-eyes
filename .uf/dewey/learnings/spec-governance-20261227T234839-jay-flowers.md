---
tag: spec-governance
author: jay-flowers
category: gotcha
created_at: 2026-12-27T23:48:39Z
identity: spec-governance-20261227T234839-jay-flowers
tier: draft
as_of: "snake-eyes@58d28e418229b29c10beaed7182ed2b27a975772"
---

The pin-move verification duty follows the claim, not the requirement block: when archiving supersedes a requirement that cited diff-fixture evidence at retired pins and promised a re-check "when the pin moves," and a surviving requirement re-asserts the same downgrade claim, the new spec of record inherits the duty — it must name re-checked fixtures at the current pins, cite the green gate run as behavioral evidence, or bind the re-check to its tracking issue number. Dropping the citation while keeping the claim breaks the evidence chain silently, and the fix belongs in the same PR that moved the pins.
