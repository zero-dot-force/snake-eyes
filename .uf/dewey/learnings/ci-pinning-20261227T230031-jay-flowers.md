---
tag: ci-pinning
author: jay-flowers
category: gotcha
created_at: 2026-12-27T23:00:31Z
identity: ci-pinning-20261227T230031-jay-flowers
tier: draft
as_of: "snake-eyes@bb6b21a77f17024da3d1db37295c6b66a75df232"
---

A two-pin coherence assert proves both pins name the same release, not that the SHA is that release's commit: it catches dependabot's SHA+comment bumps but not a manual bump with a stale comment, so SHA-from-tag-deref verification (CI-002) stays a pin-setting review duty.
