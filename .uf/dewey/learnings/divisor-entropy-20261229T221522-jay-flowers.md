---
tag: divisor-entropy
author: jay-flowers
category: pattern
created_at: 2026-12-29T22:15:22Z
identity: divisor-entropy-20261229T221522-jay-flowers
tier: draft
as_of: "snake-eyes@46809181dbb906439a3fe0dc3c5a2206a553cf0f"
---

A PR whose diff is confined to a `uses:` pin line in .github/workflows/ (reusable-workflow version bump, both sides full-40-char SHA-pinned with matching version comments) has a provable zero structural-entropy delta: .github/ YAML is not part of the analyzed Python module graph, so the analyzed source tree is byte-identical base→head, every package metric delta (Ca, Ce, Instability, Abstractness, Distance, LCOM) is zero by construction, and a new circular dependency is impossible because the dependency graph is unchanged. The meaningful review signal for such a PR is the immutable diff itself plus the head-run structural gate; no metric gate can fire.
