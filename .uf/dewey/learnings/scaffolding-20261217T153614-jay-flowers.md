---
tag: scaffolding
author: jay-flowers
category: gotcha
created_at: 2026-12-17T15:36:14Z
identity: scaffolding-20261217T153614-jay-flowers
tier: draft
as_of: "snake-eyes@8ca7c0a6e9f43560513108b200f89b6418d58482"
evidence:
  - "session:ses_d7b6206e4ffeCmsg3GqPsM4CZR"
  - "zero-dot-force/snake-eyes#64"
---

Scrubbing a name from a scaffold-managed template file only in the consuming repository drifts it from the canonical source; apply the same edit upstream too, or the next scaffold refresh can silently reintroduce the name or freeze the local copy out of updates.
