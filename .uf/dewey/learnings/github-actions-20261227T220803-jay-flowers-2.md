---
tag: github-actions
author: jay-flowers
category: pattern
created_at: 2026-12-27T22:08:03Z
identity: github-actions-20261227T220803-jay-flowers-2
tier: draft
as_of: "snake-eyes@0261a7ebb6020b01edeb7fbcf607f2a73e555467"
---

Aggregating required-check semantics into an `if: always()` ci-ok job with a truth-table script catches every dependency failure mode (failure, cancelled, skipped-when-it-should-have-run) and turns skip-predicate drift between a job's `if:` and the script into a loud red instead of a silent hole — the pattern to copy for future required checks in sibling analyzers.
