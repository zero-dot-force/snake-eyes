## Why

PR #123 makes the structural gate merge-blocking: the standalone advisory workflow is deleted, the gate becomes a job in `.github/workflows/ci.yml`, and `CI OK` — the repository's one required check — now requires it on code pull requests, with both pins at the v0.7.0 tag pair and the dependabot/automerge guards removed (#122, #86). The Spec-First mandate covers configuration changes, and the pending `structural-gate` backfill still asserted the advisory posture, the deleted workflow, and the v0.5.0 pins as current — an un-archived artifact contradicting shipped configuration. The review council flagged the gap as CRITICAL; this change records the flip and archives the superseded backfill.

## What Changes

- Adds `openspec/changes/require-structural-gate/` (this change): proposal, design, tasks, and a `structural-gate` delta whose ADDED/MODIFIED/REMOVED entries name every reversed requirement.
- Records the gate as shipped in PR #123: a `structural-gate` job in `.github/workflows/ci.yml` that runs only on code pull requests targeting `main` (`github.event_name == 'pull_request' && needs.scope.outputs.code == 'true'`), invoking the reusable gate pinned at the v0.7.0 tag pair — `uses:` SHA `2a2b745db4e579cbda68513031f3e34cc0ec940b` (`# v0.7.0` comment) with `with: version: "v0.7.0"` — under `permissions: contents: read`.
- Adds the required-via-CI-OK posture: the `ci-ok` job requires `GATE=success` on code pull requests and `GATE=skipped` on chore pull requests and pushes, and fails CI OK on any other state, so gate failures block merge while structural verdicts stay COMMENT.
- Replaces the removed dependabot/automerge pin guards with an always-run coherence check in the required set: the `ci-ok` job compares the `# vX.Y.Z` comment on the `uses:` line with the `with: version:` value and fails CI OK on mismatch, so a skewed pin pair can never merge.
- Reverses the advisory posture: REMOVED "The gate never fails a pull request" — a red CI OK on a code pull request now blocks merge and always means infrastructure failure (pin mismatch, missing toolchain, timeout), never a structural verdict.
- Archives the superseded `structural-gate` backfill (as `openspec/changes/archive/2026-12-27-structural-gate/`), creating `openspec/specs/structural-gate/spec.md`; this change archives in turn so the spec of record matches the shipped configuration.
- No analyzer code, protocol surface, test, or dependency changes.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `structural-gate`: the gate is required via CI OK on code pull requests, runs as a `ci.yml` job at the v0.7.0 tag pair, and its pin pair is enforced by a coherence check in the required set instead of dependabot/automerge guards.

### Removed Capabilities

None.

## Impact

- `.github/workflows/ci.yml` — the `structural-gate` job and the `ci-ok` job's required-gate truth table (already on this PR branch); the pin-coherence check lands in the commit immediately following this spec record.
- `.github/dependabot.yml` and `.github/workflows/dependabot-automerge.yml` — vibe-check guards removed (this PR); the coherence check in the required set replaces them.
- `.github/workflows/vibe-check-structural-gate.yaml` — deleted (this PR); the gate now runs as a `ci.yml` job.
- `openspec/specs/structural-gate/spec.md` — created by archiving the superseded backfill and updated by archiving this change; the spec of record matches the shipped configuration.
- No analyzer code, protocol, coverage-gate, or CI-gate changes: the ruff/mypy/pytest gates and the 85%/95% coverage thresholds are untouched.

## Constitution Alignment

- **Protocol Fidelity — PASS.** No JSON-RPC method, request, or response is touched; the gate and CI OK are CI/operations surface outside the analyzer protocol.
- **Detection Accuracy — PASS.** No detection logic changes; the gate adds a required design-quality signal and does not alter effect detection.
- **Python-Native Analysis — PASS.** No snake-eyes analysis code changes; the gate observes the tree with the pinned vibe-check/ripwire toolchain rather than altering how Python is analyzed.
- **Testability — PASS.** The contract is recorded as testable requirements in this change's delta; verification is `openspec validate`, structural workflow checks, the nine-row truth-table verification recorded in review, and the live PR runs.
- **Analysis Safety — PASS.** No analyzed-code path changes in the analyzer; the gate runs pinned tooling with `permissions: contents: read`, and analyzed source remains untrusted input to static analysis only.
