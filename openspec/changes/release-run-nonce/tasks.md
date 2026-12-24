<!--
  [P] marks tasks eligible for parallel execution.
  Add [P] when a task: (a) touches different files from
  other [P] tasks in the group, (b) has no dependency
  on prior tasks in the group, and (c) can safely execute
  without ordering constraints.
  Do NOT add [P] when tasks modify the same file —
  parallel workers will cause merge conflicts.
  Tasks without [P] run sequentially first, then [P]
  tasks run in parallel.
-->

## 1. Release run-name and nonce input (first shipped in PR #76; recorded here retroactively)

- [x] 1.1 Add the optional `nonce` input to `.github/workflows/release.yml`'s `workflow_dispatch` trigger: `required: false`, `type: string`, `default: ""`, described as a dispatcher's random ID for the run
- [x] 1.2 Add `run-name: release ${{ inputs.tag }} ${{ inputs.nonce }}` so the run's display title carries the tag and nonce
- [x] 1.3 Extend the workflow header comment with the dispatcher path: why the nonce is sent, that it isn't a secret, and that by-hand dispatches leave it out
- [x] 1.4 Verify the workflow with `actionlint` and confirm the concurrency group, `release` environment, and PyPI trusted-publisher registration are untouched

## 2. Spec backfill

- [x] 2.1 Add `openspec/changes/release-run-nonce/proposal.md` recording the why, the capability delta, the impact, and constitution alignment
- [x] 2.2 Add `openspec/changes/release-run-nonce/design.md` recording the run-naming contract and the preserved invariants
- [x] 2.3 Add `openspec/changes/release-run-nonce/specs/release-pipeline/spec.md` with the ADDED requirement for run naming under the `release-pipeline` capability
- [x] 2.4 Add `openspec/changes/release-run-nonce/.openspec.yaml` (`schema: spec-driven`, `created: 2026-12-24`)
- [x] 2.5 Validate the change with the `openspec` CLI
