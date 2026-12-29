---
tag: ci-pinning
author: jay-flowers
category: pattern
created_at: 2026-12-29T22:15:17Z
identity: ci-pinning-20261229T221517-jay-flowers
tier: draft
as_of: "snake-eyes@46809181dbb906439a3fe0dc3c5a2206a553cf0f"
---

When a reusable-workflow pin bump's only functional delta expands a fail-closed CI-skip allowlist (e.g. pr-scope toolkit_paths), assess detection loss, not skip existence: enumerate what the skipped jobs actually ingest, verify the classifier's fail-closed default and identity gates (author login, branch pattern, merge-parent verification, path/mode confinement), and check whether any automated check ever validated the newly skippable paths — if none did, the expansion is zero marginal detection loss and the residual risk is bounded by owner identity plus human review.
