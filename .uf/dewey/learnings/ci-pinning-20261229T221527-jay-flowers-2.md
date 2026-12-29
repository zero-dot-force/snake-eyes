---
tag: ci-pinning
author: jay-flowers
category: pattern
created_at: 2026-12-29T22:15:27Z
identity: ci-pinning-20261229T221527-jay-flowers-2
tier: draft
as_of: "snake-eyes@46809181dbb906439a3fe0dc3c5a2206a553cf0f"
---

In snake-eyes' ci.yml, the pr-scope.yml pin governs which PRs skip the Python matrix: ship v0.14.2 widens the toolkit-output default from .opencode/ to .opencode/ plus .uf/schemas/ (verified by upstream compare), so a PR touching only those tracked paths scopes as chore — test and structural-gate report SKIPPED and CI OK still passes, because ci-ok expects skipped when scope.outputs.code is false. A rollout PR showing scope SUCCESS with test SKIPPED is designed behavior, not a gate bypass; any file outside the toolkit paths still runs the full matrix, and release-time enforcement is unchanged because tag-release preflight names test (3.11)/test (3.12) in ci_checks and reruns the gates on the tag.
