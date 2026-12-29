---
tag: github-actions
author: jay-flowers
category: decision
created_at: 2026-12-29T22:15:28Z
identity: github-actions-20261229T221528-jay-flowers
tier: draft
as_of: "snake-eyes@46809181dbb906439a3fe0dc3c5a2206a553cf0f"
---

When CI scope-classification logic lives in an upstream reusable workflow, the consuming repo's regression protection is layered, not duplicated: (1) the upstream test suite must be green at the exact pinned commit SHA with the tag dereference verified, (2) the repo's always-run required check must assert exact job-state literals (success/skipped, no catch-all pass) so any scope/job incoherence fails red, and (3) the bump PR itself runs full CI through the new version, exercising the code-classification path end-to-end. A repo-side test of the skip default would re-implement upstream logic and test a copy, not the workflow — reject it on cost/benefit for pin-bump PRs.
