---
tag: github-actions
author: jay-flowers
category: pattern
created_at: 2026-12-27T23:00:31Z
identity: github-actions-20261227T230031-jay-flowers
tier: draft
as_of: "snake-eyes@bb6b21a77f17024da3d1db37295c6b66a75df232"
---

A required-check aggregation script must compare dependency results against exact literals (= success / = skipped) with no catch-all pass, so cancelled and every unexplained state fail red implicitly; a negative match like != failure silently greens a cancelled or hung upstream job and unblocks merge.
