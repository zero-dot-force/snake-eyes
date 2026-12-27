<!--
  [P] markers omitted: this is a retroactive backfill of shipped
  work plus one review-feedback round landing on the same PR;
  every task is already complete at the time of recording.
-->

## 1. Structural gate (first shipped in PR #84; recorded here retroactively)

- [x] 1.1 Add `.github/workflows/vibe-check-structural-gate.yaml`: pull_request trigger on `main`, per-ref concurrency with cancel-in-progress, and `permissions: contents: read`
- [x] 1.2 Invoke the reusable gate pinned by commit SHA (the vibe-check#211 merge, Python support) with the release binary pinned at `with: version: "v0.5.0"`, leaving the tighten-only overrides commented at the protected defaults
- [x] 1.3 Record the Python posture: ripwire graphs are always partial and `diff --gate` downgrades partial to COMMENT, so the check comments and never fails a PR
- [x] 1.4 Scaffold the vibe-check tooling — the `/vibe-check` command and the vibe-check-reporter, mx-f-architecture-trend, and divisor-entropy agents — and register divisor-entropy in `.uf/review-matrix.yaml` and `.uf/reviewer-capabilities.yaml`

## 2. Review-feedback hardening (PR #84 review round; shipped with this backfill)

- [x] 2.1 Add the failure-posture and external-chain block to the workflow header: what a red icon means, where to read the analysis, and the check's intentionally-not-required posture
- [x] 2.2 Reference the paired-pin tracking issue (#86) beside the two pins
- [x] 2.3 Exclude `zero-dot-force/vibe-check` from dependabot's actions group and guard dependabot-automerge against standalone vibe-check bumps so the pin pair never advances alone
- [x] 2.4 Adapt the scaffolded tooling from Go host assumptions to this Python repository: module-path resolution from `pyproject.toml`, thresholds stated inline (no `metrics/verdict.go` citation), release-binary install guidance, `go/packages`/cgo scoped to Go language mode, and `.` (directory) instead of `./...` (package pattern) in every `vibe-check analyze` invocation
- [x] 2.5 Header: say the report is in the run's job summary (the gate posts no PR comment), state the per-PR ripwire build cost, record why fork PRs are accepted, cite CI-020, and name vibe-check's README for "Version pinning"
- [x] 2.6 Describe the advisory gate and `/vibe-check` in `AGENTS.md`

## 3. Spec backfill

- [x] 3.1 Add `openspec/changes/structural-gate/proposal.md` recording the why, the capability delta, the impact, and constitution alignment
- [x] 3.2 Add `openspec/changes/structural-gate/design.md` recording the gate contract and the preserved invariants
- [x] 3.3 Add `openspec/changes/structural-gate/specs/structural-gate/spec.md` with the ADDED requirements for the gate and the adapted tooling
- [x] 3.4 Add `openspec/changes/structural-gate/.openspec.yaml` (`schema: spec-driven`, `created: 2026-12-26`)
- [x] 3.5 Validate the change with the `openspec` CLI
