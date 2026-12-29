---
tag: vibe-check
author: jay-flowers
category: gotcha
created_at: 2026-12-29T22:15:21Z
identity: vibe-check-20261229T221521-jay-flowers
tier: draft
as_of: "snake-eyes@46809181dbb906439a3fe0dc3c5a2206a553cf0f"
---

vibe-check analyze fails closed with exit 2 on any Python target when the ripwire binary on PATH does not match its pin (observed: pinned 0.7.0 @ 5a3df04, host has 0.7.2-dev via mise). The failure is environmental, not ref-specific — base and PR sides fail identically — and there is no CLI flag to override the pin, so the divisor-entropy local measurement degrades until vibe-check's pin advances or the pinned ripwire version is restored on PATH. When this happens, report the mismatch verbatim, never diff over missing files, and fall back to diff-based inference plus the CI head-run structural gate.
