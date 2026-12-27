---
tag: vibe-check
author: jay-flowers
category: gotcha
created_at: 2026-12-27T21:48:17Z
identity: vibe-check-20261227T214817-jay-flowers
tier: draft
as_of: "snake-eyes@0261a7ebb6020b01edeb7fbcf607f2a73e555467"
---

Scaffolded tooling files whose governance record declares them caller-owned and adapted (language-matched examples, inline thresholds, no upstream-source citations) silently revert to the template's defaults on every `scaffold init --force` regeneration — the tool cannot preserve decisions it doesn't know about. A v0.7.0 regeneration of vibe-check-scaffolded files in a Python repo reverted `./src/snake_eyes` examples to Go-generic `./internal`, dropped the "this Python codebase" description, and restored `metrics/verdict.go` citations the recorded adaptation had removed — leaving an active spec requirement ("Vibe-check tooling matches the repository") unsatisfied with no spec delta in the change. Regenerating governed scaffold files is a spec-workflow event: diff the regenerated output against the repo's recorded adaptation requirements (spec deltas, tasks, prior learnings), and either re-apply the adaptation or amend the record in the same change cycle.
