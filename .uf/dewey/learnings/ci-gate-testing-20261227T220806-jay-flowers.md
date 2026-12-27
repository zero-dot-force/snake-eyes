---
tag: ci-gate-testing
author: jay-flowers
category: pattern
created_at: 2026-12-27T22:08:06Z
identity: ci-gate-testing-20261227T220806-jay-flowers
tier: draft
as_of: "snake-eyes@0261a7ebb6020b01edeb7fbcf607f2a73e555467"
---

Truth-table verification of an inline CI gate script is one-time evidence unless the harness lands in the repo: a PR-body table plus an out-of-repo bash runner prove the rows at review time, but nothing in CI re-checks them, so a later edit can silently flip merge semantics on the single required check. "No workflow tests exist and PyYAML would violate zero-waste" is a false dilemma — a zero-dep bash runner, or a pytest that extracts the `run:` block as text, tests a bash script with tools the stack already has.
