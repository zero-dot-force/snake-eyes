---
tag: ci-pinning
author: jay-flowers
category: gotcha
created_at: 2026-12-29T22:15:27Z
identity: ci-pinning-20261229T221527-jay-flowers
tier: draft
as_of: "snake-eyes@46809181dbb906439a3fe0dc3c5a2206a553cf0f"
---

pr-scope's toolkit-rollout CI skip is driven by an upstream-owned default path list (`.opencode/`, extended to `.uf/schemas/` in ship v0.14.2). When the toolkit grows a new tracked output root, rollout PRs under it fail closed to full CI (test matrix + structural-gate ripwire build) until upstream ships a pr-scope release covering the new path and every consumer advances its `uses:` pin. Treat 'toolkit gained a new artifact root' as a trigger to check pr-scope's default paths and bump the pin, exactly as snake-eyes PR #147 did for `.uf/schemas/`.
