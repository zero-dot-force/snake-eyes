## Context

PR #84 added the vibe-check structural gate: a caller workflow invoking a pinned reusable gate, plus `vibe-check init` scaffolded tooling (the `/vibe-check` command and the vibe-check-reporter, mx-f-architecture-trend, and divisor-entropy agents) and divisor-entropy's registration in the review matrix. The change — +1,550 lines across seven files — shipped without spec artifacts, and the review council flagged that as a CRITICAL Spec-First violation. This change backfills the record, folding in the review-round hardening that lands on the same PR.

## Goals / Non-Goals

### Goals

- Record the gate contract as shipped: pull-request trigger on `main`, per-ref concurrency with cancel-in-progress, `permissions: contents: read`, the two-pin invocation (`uses:` commit SHA at the vibe-check#211 merge; `with: version: "v0.5.0"`), and the tighten-only override block left commented at the protected defaults (instability 0.15 / distance 0.20 / LCOM 2).
- Record the advisory failure posture: Python ripwire graphs are always partial, `diff --gate` downgrades partial to COMMENT, so the check posts a comment and never fails a PR; a red icon is a workflow/infrastructure failure, not a structural verdict.
- Record the paired-pin rule: the SHA and version pins move together to the first vibe-check release including #211 (tracked in #86), with dependabot grouping and auto-merge exclusions preventing a lone advance.
- Record the tooling adaptation: `vibe-check init` scaffolds for a Go host repository; this repository is Python, so module-path resolution, threshold citations, install guidance, and language-mode scoping are adapted.

### Non-Goals

- No threshold tightening: the tighten-only overrides stay commented; binding any is a future human decision.
- No required-check enforcement and no branch-protection changes: the gate is intentionally advisory.
- No fork-PR exclusion: whether to add a caller-side `if:` guard is tracked as a follow-up issue, not decided here.
- No cache-seeding change: the per-PR cold build (~4.5 min) is accepted; seeding from the default branch is a follow-up issue.
- No analyzer, protocol, or source changes.

## Decisions

### Decision: advisory gate, never required

The gate runs on every pull request to `main` and always concludes as a comment for Python: ripwire's Python graphs are partial by design, and `diff --gate` downgrades partial results to COMMENT. A failing check would be noise, and `main` has no required checks to begin with.

*Rationale:* the signal's value is the posted analysis (drift visibility), not a merge gate. Making the check required is a separate human decision recorded as a follow-up, not folded in here.

### Decision: two pins, moved together or not at all

`uses:` pins the reusable workflow by commit SHA (the #211 merge that teaches the gate Python); `with: version:` pins the release binary (`v0.5.0`). Dependabot bumps the SHA; nothing bumps the version, and v0.6.0 predates #211, so the pair cannot be validated until the next release ships both. Until #86 moves them together, dependabot excludes vibe-check from its actions group (so a bump never rides in a grouped update) and dependabot-automerge skips standalone vibe-check bumps (so they wait for a person).

*Rationale:* a lone auto-merged SHA bump would land an unvalidated pin pair on `main` with no required check to stop it. Group exclusion and the automerge guard are both needed: grouped bump titles are generic, so a title-based guard alone cannot catch bundled bumps.

### Decision: scaffolded tooling is caller-owned and adapted

`vibe-check init` generates tooling describing a Go host repository. This repository is Python (no `go.mod`, no `metrics/verdict.go`), so the adapted files resolve module paths from `pyproject.toml`, state gate thresholds inline instead of citing absent Go sources, point install guidance at the release binary (with `go install` as the Go-toolchain fallback), and scope the `go/packages`/cgo execution-surface discussion to Go language mode. `vibe-check analyze` takes a directory, never a package pattern; the adapted files pass `.` consistently.

*Rationale:* the scaffolder documents that generated files are caller-owned. Leaving Go assumptions in place would misdirect every review session that runs them.

## Risks / Trade-offs

- **Four-link external chain.** Pinned workflow SHA → `v0.5.0` binary + checksums → ripwire 0.7.0 built from source (mis-stamped Linux release binaries; redhat-et/ripwire#1110 — the source-build link drops when a stamped release ships) → ubuntu-latest toolchain (gcc-14/g++-14/cmake). A failure anywhere in the chain is a workflow failure, never a structural verdict; the header's failure-posture block records where to look.
- **Cold-build cost.** The pull_request-only trigger and branch-scoped cache mean each new PR builds ripwire from source (~4.5 min); accepted for now, tracked as a follow-up issue.
- **Python partiality.** Every run comments; the verdict channel is never exercised, so the signal is informational and consumes review budget. The divisor-entropy registration records the deferred-value intent; tracked as a follow-up issue.
- **Filename convention.** The workflow filename keeps its scaffolded name, which does not carry the `ci_` consumer prefix CI-010 requires; the pack-vs-practice conflict (every existing workflow is `.yml` and unprefixed) is a tracked human decision (#88), not silently accepted here.
- **Verification.** The contract has no unit tests in this Python project; the workflow is validated structurally (YAML parse, callee-input cross-check) and observed on pull requests, per `tasks.md`.
