---
tag: dependency-pinning
author: jay-flowers
category: pattern
created_at: 2026-12-26T17:50:34Z
identity: dependency-pinning-20261226T175034-jay-flowers
tier: draft
as_of: "snake-eyes@85d6b052f075ceafc643d02ebc2ecaf9c31f691f"
evidence:
  - "session:ses_d4c8d8d28ffecrLuzoAePpQW38"
---

Dependabot bumps `uses:` SHAs but never `with:` version inputs, and grouped-update PR titles are generic — so a two-pin invariant needs a group exclusion (for bundled bumps) plus an automerge name-guard (for standalone bumps), and that protection must outlive the first synchronized pin move or the skew hazard returns on the very next release.
