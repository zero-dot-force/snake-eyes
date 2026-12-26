---
tag: vibe-check
author: jay-flowers
category: gotcha
created_at: 2026-12-26T16:47:34Z
identity: vibe-check-20261226T164734-jay-flowers
tier: draft
as_of: "snake-eyes@018302429ddfaf4baf948ea2c9ce0c28f901f8ff"
---

`vibe-check init` scaffolds agent/command files with Go-repository language ("Go codebase" descriptions, go.mod modulePath resolution, `./...` package patterns, go/packages/cgo security notes, metrics/verdict.go source refs) even when the target repository is Python; only the reusable CI gate handles Python (via ripwire). Adapt scaffolded content against CP-001/CP-002 before merge — the scaffold contract explicitly makes the files caller-owned.
