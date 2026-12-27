---
tag: ci-pinning
author: jay-flowers
category: decision
created_at: 2026-12-27T23:00:26Z
identity: ci-pinning-20261227T230026-jay-flowers
tier: draft
as_of: "snake-eyes@bb6b21a77f17024da3d1db37295c6b66a75df232"
---

Replacing a two-pin dependency's dependabot group exclusion and automerge guard with a single consistency assertion is safe only when the assertion is classification-independent: run it in the always()-on required-check job's first step, before any event-class branching, so a skewed pair fails even when the scope classifier routes the bump PR to the chore path — a placement that also hard-enforces the version comment's presence.
