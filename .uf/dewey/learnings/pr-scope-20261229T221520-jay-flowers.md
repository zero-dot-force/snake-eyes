---
tag: pr-scope
author: jay-flowers
category: context
created_at: 2026-12-29T22:15:20Z
identity: pr-scope-20261229T221520-jay-flowers
tier: draft
as_of: "snake-eyes@46809181dbb906439a3fe0dc3c5a2206a553cf0f"
---

In snake-eyes' ci.yml, the scope job calls ship's pr-scope.yml with no input overrides (only a permissions block), so PR-classification defaults — learnings_dir, toolkit_paths, toolkit_author — are owned by the pinned upstream version. Bumping the pin IS the mechanism for adopting upstream scoping changes (v0.14.2 extended the toolkit default to cover the tracked .uf/schemas/ directory, so schema-rollout PRs scope as toolkit and skip the test matrix and structural gate). The category-level comment above the pin intentionally defers path-level detail to ship's README, so widening the toolkit definition upstream does not require a comment update here.
