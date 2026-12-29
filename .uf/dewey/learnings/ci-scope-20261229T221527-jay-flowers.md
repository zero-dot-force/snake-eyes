---
tag: ci-scope
author: jay-flowers
category: pattern
created_at: 2026-12-29T22:15:27Z
identity: ci-scope-20261229T221527-jay-flowers
tier: draft
as_of: "snake-eyes@46809181dbb906439a3fe0dc3c5a2206a553cf0f"
---

A pinned reusable-workflow bump that widens a CI skip-path default (pr-scope toolkit_paths gaining .uf/schemas/) is regression-safe when the newly skip-eligible prefixes are disjoint from the skipped jobs' analysis scope (src/ and tests/ for the Python matrix; Python source for the structural gate) AND the classifier stays fail-closed: every changed file under a toolkit prefix, mode whitelist for regular files only, --no-renames so a rename counts as both sides, merge-commit parent equal to the PR head, empty or unrecognized diff forcing full CI. Verify disjointness and fail-closure before approving such a bump; the CI workflow file itself must sit outside every toolkit prefix so gate changes can never ride a skip.
