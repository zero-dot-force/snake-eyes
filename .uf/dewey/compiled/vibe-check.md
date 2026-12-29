---
topic: vibe-check
tier: draft
compiled_at: 2026-12-29T13:35:15Z
compiled_by: dewey-distill-auto
synthesis_model: gpt-6.2-sol
sources:
  - vibe-check-20261226T164734-jay-flowers
  - vibe-check-20261226T164737-jay-flowers
  - vibe-check-20261226T223332-jay-flowers
  - vibe-check-20261227T214817-jay-flowers
  - vibe-check-20261227T230032-jay-flowers
---

# vibe-check

## Scaffolding for Python repositories

`vibe-check init` generates agent and command files with Go-specific assumptions even in Python repositories: “Go codebase” descriptions, `go.mod` module path resolution, `./...` package patterns, `go/packages` and cgo security notes, and references to `metrics/verdict.go`. [vibe-check-20261226T164734-jay-flowers]

The reusable CI gate supports Python through ripwire, but the generated files are caller-owned and must be adapted against CP-001/CP-002 before merge. [vibe-check-20261226T164734-jay-flowers]

For trend and snapshot analysis, pass the directory `.` rather than the package pattern `./...`: `mx-f-architecture-trend.md` hardcodes the pattern, while `commands/vibe-check.md` and `vibe-check-reporter.md` correctly document that `analyze` requires a directory and rejects the pattern with exit code 2. [vibe-check-20261226T164737-jay-flowers]

## Regenerating caller-owned files

Treat `scaffold init --force` as a spec-workflow event: it restores template defaults rather than preserving repository-specific adaptations such as language-matched examples, inline thresholds, and the removal of upstream source citations. [vibe-check-20261227T214817-jay-flowers]

In one v0.7.0 regeneration, `./src/snake_eyes` examples reverted to `./internal`, the “this Python codebase” description disappeared, and `metrics/verdict.go` citations returned, leaving the active requirement “Vibe-check tooling matches the repository” unmet without a corresponding spec delta. [vibe-check-20261227T214817-jay-flowers]

Diff regenerated files against the repository’s recorded adaptation requirements, including spec deltas, tasks, and prior learnings, then reapply the adaptations or amend the record in the same change cycle. [vibe-check-20261227T214817-jay-flowers]

## Python measurement and the reusable CI gate

The Python adapter in vibe-check v0.6.0 pins ripwire 0.7.0 at `5a3df04`. [vibe-check-20261226T223332-jay-flowers]

For local measurement, build ripwire from source at tag `v0.7.0`, as the snake-eyes CI structural gate does: the Linux release tarballs are mis-stamped with `built_from=unknown` (`redhat-et/ripwire#1110`). [vibe-check-20261226T223332-jay-flowers]

At vibe-check v0.7.0 (workflow SHA `2a2b745db4e579cbda68513031f3e34cc0ec940b`), the reusable structural gate declares only `contents: read`, requires the caller to run on a `pull_request` trigger, and bounds each `analyze` invocation with a timeout input that defaults to `5m`. [vibe-check-20261227T230032-jay-flowers]

The gate builds ripwire from its release tag and fails explicitly if toolchain assertions fail. [vibe-check-20261227T230032-jay-flowers]

Pin the gate’s version input explicitly for reproducible runs; it defaults to `latest`. [vibe-check-20261227T230032-jay-flowers]
