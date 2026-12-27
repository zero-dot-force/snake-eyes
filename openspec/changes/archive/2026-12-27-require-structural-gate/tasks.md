<!--
  [P] markers omitted: this is a retroactive recording of work
  already shipped on the PR #123 branch; the one task not yet
  shipped at recording time (2.1) lands in the commit immediately
  following this spec record, per the Spec-First ordering rule.
-->

## 1. Required-via-CI-OK posture (shipped in PR #123; recorded here retroactively)

- [x] 1.1 Move the structural gate into `.github/workflows/ci.yml` as a job that runs only on code pull requests targeting `main` (`github.event_name == 'pull_request' && needs.scope.outputs.code == 'true'`), with `permissions: contents: read` and per-ref cancel-in-progress
- [x] 1.2 Pin both pins at the v0.7.0 tag pair: `uses:` SHA `2a2b745db4e579cbda68513031f3e34cc0ec940b` with its `# v0.7.0` comment, and `with: version: "v0.7.0"`
- [x] 1.3 Make `CI OK` — the one required check — require the gate: `GATE=success` on code pull requests, `GATE=skipped` on chore pull requests and pushes, any other state fails
- [x] 1.4 Delete `.github/workflows/vibe-check-structural-gate.yaml` and remove the dependabot vibe-check exclusion and the automerge vibe-check guard (#86)
- [x] 1.5 Update `AGENTS.md` to describe the required gate

## 2. Pin-pair coherence (PR #123 review round; lands with this change)

- [x] 2.1 Add an always-run coherence check to the `ci-ok` job: check out the repository, compare the `# vX.Y.Z` comment on the `uses:` line with the `with: version:` value, and fail CI OK with an error naming the pin mismatch

## 3. Spec record

- [x] 3.1 Add `openspec/changes/require-structural-gate/proposal.md` recording the why, the capability delta, the impact, and constitution alignment
- [x] 3.2 Add `openspec/changes/require-structural-gate/design.md` recording the reversed posture, the coherence enforcement, and the preserved invariants
- [x] 3.3 Add `openspec/changes/require-structural-gate/specs/structural-gate/spec.md` with the ADDED/MODIFIED/REMOVED delta naming every reversed requirement
- [x] 3.4 Add `openspec/changes/require-structural-gate/.openspec.yaml` (`schema: spec-driven`, `created: 2026-12-27`)
- [x] 3.5 Archive the superseded `structural-gate` backfill, creating `openspec/specs/structural-gate/spec.md`
- [x] 3.6 Fill in the `structural-gate` spec Purpose and archive this change so the spec of record matches the shipped configuration
- [x] 3.7 Validate the change and the resulting spec with the `openspec` CLI
