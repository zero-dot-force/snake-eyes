---
tag: spec-governance
author: jay-flowers
category: gotcha
created_at: 2026-12-27T21:48:20Z
identity: spec-governance-20261227T214820-jay-flowers
tier: draft
as_of: "snake-eyes@0261a7ebb6020b01edeb7fbcf607f2a73e555467"
---

Spec requirements that cite concrete pinned commits and demand re-verification "when the pin moves" create a verification duty that falls due inside the very PR that moves the pin. If that PR doesn't record the re-check — per evidence class (child-process surface, diff-fixture downgrade behavior, derivation of the tag→SHA mapping) — the spec's evidence chain silently breaks at the commit it names, and post-merge the spec cites retired pins. A pin-move PR should document each re-checked fixture/evidence class at the new pins, or explicitly record why a re-check was skipped; a green gate run at the new pin is strong behavioral evidence and should be named as such where the citations live.
