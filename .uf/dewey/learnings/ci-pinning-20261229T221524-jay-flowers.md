---
tag: ci-pinning
author: jay-flowers
category: gotcha
created_at: 2026-12-29T22:15:24Z
identity: ci-pinning-20261229T221524-jay-flowers
tier: draft
as_of: "snake-eyes@46809181dbb906439a3fe0dc3c5a2206a553cf0f"
---

An always-run consistency check over a scope job's outputs (the ci-ok pattern: code='false' requires test='skipped', code='true' requires test='success') validates wiring between the scope job and downstream jobs, not classification correctness — a code PR misclassified as toolkit skips the entire matrix with every check green. Misclassification protection must live in the classifier's fail-closed conditions (event type, author, branch pattern, path prefixes, file modes, no renames, merge-commit verification) plus human review of pin-bump PRs. Do not describe such a consistency check as catching wrongly-skipped test runs; it cannot.
