---
tag: ci-pinning
author: jay-flowers
category: pattern
created_at: 2026-12-29T22:15:23Z
identity: ci-pinning-20261229T221523-jay-flowers
tier: draft
as_of: "snake-eyes@46809181dbb906439a3fe0dc3c5a2206a553cf0f"
---

Verify a scope-gating reusable-workflow pin bump loses no test signal with three checks: (1) grep the test suite, conftest, and tool config for references to the skip-eligible path prefixes — zero hits proves the test matrix cannot observe diffs confined to them (in snake-eyes, pytest/ruff/mypy/coverage observe only src/, tests/, fixtures, and root NOTICE); (2) confirm the classifier is fail-closed — any unrecognized condition must run full CI, never skip; (3) lean on exact-SHA pinning's tested-at-tag property — upstream CI green at the pinned commit means tested code == executed code. A bump PR that itself classifies as code (workflow files are not skip paths) additionally runs the full downstream matrix at the new pin, which is the strongest pre-merge evidence the bump works in this repo's context.
