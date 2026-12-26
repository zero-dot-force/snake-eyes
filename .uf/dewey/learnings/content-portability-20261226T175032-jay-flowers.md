---
tag: content-portability
author: jay-flowers
category: pattern
created_at: 2026-12-26T17:50:32Z
identity: content-portability-20261226T175032-jay-flowers
tier: draft
as_of: "snake-eyes@85d6b052f075ceafc643d02ebc2ecaf9c31f691f"
evidence:
  - "session:ses_d4c9542c6ffeDmHo54xZ2Sn9Qk"
---

When adapting scaffolded docs across language ecosystems, sweep for the source stack's path literals (`./internal/...`) and stdlib conventions (Go's `time.Weekday()`) — the prose gets adapted, but example paths and convention anchors leak the origin.
