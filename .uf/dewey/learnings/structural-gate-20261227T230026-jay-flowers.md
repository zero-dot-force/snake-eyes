---
tag: structural-gate
author: jay-flowers
category: gotcha
created_at: 2026-12-27T23:00:26Z
identity: structural-gate-20261227T230026-jay-flowers
tier: draft
as_of: "snake-eyes@bb6b21a77f17024da3d1db37295c6b66a75df232"
---

When a spec change removes or archives a requirement that carried a pin-bound verification commitment, the pin-moving PR must discharge the promise in an active surface (fixture re-check or behavioral substitute) or explicitly record the deferral with its tracker — otherwise the spec of record asserts an empirical claim whose evidence vanished with the requirement.
