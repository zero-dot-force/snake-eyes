---
tag: ci-shell
author: jay-flowers
category: pattern
created_at: 2026-12-27T23:00:36Z
identity: ci-shell-20261227T230036-jay-flowers
tier: draft
as_of: "snake-eyes@bb6b21a77f17024da3d1db37295c6b66a75df232"
---

To extract-and-assert pin pairs from a workflow file inside a set -euo pipefail step, use mapfile -t arr < <(sed -nE '<strict-regex>/p' file) plus an explicit array-length check rather than grep -c: process substitution swallows sed's failure, zero matches yield an empty array instead of an aborted script, and the length check lets the step emit its intended ::error annotation before exit 1; constraining the capture to a strict character class (v[0-9]+\.[0-9]+\.[0-9]+) makes interpolating it into an annotation injection-proof.
