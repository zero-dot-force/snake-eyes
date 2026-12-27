## Why

PR #84 added the vibe-check structural gate — a reusable-workflow PR check, the `vibe-check init` scaffolded tooling files, and divisor-entropy's registration in the review matrix — a +1,550-line configuration and governance change without a preceding spec artifact. The constitution's Spec-First Development mandate covers configuration changes, and its exemption list is closed (constitution amendments, typo corrections, comment-only changes, single-line formatting); a CI gate plus tooling and matrix registration qualifies for none of them. The review council flagged the gap as CRITICAL.

The underlying need is structural visibility: the repo's CI gates (ruff, mypy, pytest) cover correctness and coverage, but nothing watches design quality — coupling, instability, distance, LCOM — over time. The vibe-check gate adds that signal as an advisory report in each PR run's job summary, and the scaffolded tooling (`/vibe-check`, the reporter, the trend analyst) makes the same snapshots usable in review sessions.

This change is the requested backfill: a minimal OpenSpec change recording the structural-gate contract — the pinned two-pin invocation, the advisory failure posture, the paired-pin maintenance rule, and the tooling's Python adaptation — so the gate has the reviewable record the constitution requires.

## What Changes

- Adds `openspec/changes/structural-gate/` (this change): proposal, design, tasks, and a `structural-gate` capability delta recording the gate and tooling contracts.
- Documents the gate as shipped in PR #84: `.github/workflows/vibe-check-structural-gate.yaml` runs on pull requests to `main` with `permissions: contents: read`, calling the reusable gate pinned by commit SHA (the vibe-check#211 merge, Python support) with the release binary pinned at `v0.5.0`; Python ripwire graphs are always partial, and `diff --gate` downgrades partial to COMMENT, so the check comments and never fails a PR.
- Records the paired-pin maintenance rule: the `uses:` SHA and the `with: version:` pin move together to the first vibe-check release including zero-dot-force/vibe-check#211 (tracked in #86); until then dependabot keeps vibe-check bumps out of its actions group and dependabot-automerge never auto-merges a standalone vibe-check bump.
- Records the review-round hardening shipped on the same PR: a failure-posture and external-chain header block, and the scaffolded tooling adapted from its Go host assumptions to this Python repository.
- No analyzer code, protocol surface, test, or dependency changes.

## Capabilities

### New Capabilities

- `structural-gate`: the structural-quality PR check contract — pinned advisory invocation, paired-pin maintenance, and the vibe-check tooling that renders and trends its snapshots.

### Modified Capabilities

None.

### Removed Capabilities

None.

## Impact

- `.github/workflows/vibe-check-structural-gate.yaml` — advisory PR check (comments; never fails a PR for Python).
- `.github/dependabot.yml` and `.github/workflows/dependabot-automerge.yml` — vibe-check bumps stay standalone and never auto-merge until both pins move together (#86).
- `.opencode/commands/vibe-check.md` and `.opencode/agents/vibe-check-reporter.md`, `mx-f-architecture-trend.md`, `divisor-entropy.md` — vibe-check tooling adapted to this Python repo.
- `.uf/review-matrix.yaml` and `.uf/reviewer-capabilities.yaml` — divisor-entropy registration; the deferred-value posture is tracked as a follow-up issue.
- No analyzer code, protocol, coverage-gate, or CI-gate changes: the ruff/mypy/pytest gates and the 85%/95% coverage thresholds are untouched.

## Constitution Alignment

- **Protocol Fidelity — PASS.** No JSON-RPC method, request, or response is touched; the gate is CI/operations surface outside the analyzer protocol.
- **Detection Accuracy — PASS.** No detection logic changes; the gate adds an advisory design-quality signal and does not alter effect detection.
- **Python-Native Analysis — PASS.** No snake-eyes analysis code changes; the gate observes the tree with the pinned vibe-check/ripwire toolchain rather than altering how Python is analyzed.
- **Testability — PASS.** The gate contract is documented as testable requirements in `openspec/changes/structural-gate/specs/structural-gate/spec.md`; its verification story is `actionlint`-style workflow validation plus reading the report in the check's job summary on pull requests, not Python coverage.
- **Analysis Safety — PASS.** No analyzed-code path changes in the analyzer; the gate runs pinned tooling (the `v0.5.0` release binary with checksums, source-built ripwire 0.7.0) with `permissions: contents: read`, and the open trust questions (fork PRs) are tracked as follow-up issues rather than silently assumed.
