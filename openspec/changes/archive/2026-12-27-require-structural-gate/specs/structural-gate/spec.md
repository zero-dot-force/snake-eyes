## Relationship to Prior Spec

This delta modifies the `structural-gate` capability spec. The spec of record was created by archiving the superseded `structural-gate` backfill (`openspec/changes/archive/2026-12-27-structural-gate/`), which recorded the gate PR #84 shipped: a standalone advisory workflow pinned at v0.5.0 that never failed a pull request, with dependabot grouping and automerge guards keeping the pin pair from advancing alone. PR #123 reverses that posture per #122: the gate is a `ci.yml` job pinned at the v0.7.0 tag pair, CI OK — the repository's one required check — requires it on code pull requests, and the guards are replaced by a coherence check in the required set.

## ADDED Requirements

### Requirement: CI OK requires the structural gate

The `ci-ok` job in `.github/workflows/ci.yml` — the repository's one required check — SHALL require the structural gate on code pull requests and SHALL fail on every state it cannot explain: `GATE=success` is required on code pull requests, `GATE=skipped` is required on chore pull requests and pushes, and any other gate or scope state fails CI OK.

#### Scenario: Code pull request

- **WHEN** a code-classified pull request targeting `main` runs the workflow
- **THEN** CI OK requires the structural-gate job to have concluded `success` and fails on any other gate state

#### Scenario: Chore pull request or push

- **WHEN** the pull request is chore-classified or the event is a push
- **THEN** CI OK requires the structural-gate job to be `skipped` and fails if the gate ran or failed

#### Scenario: Unexplainable state

- **WHEN** the `scope` job is not `success`, or its `code` output is neither `true` nor `false`, or the `test` result is inconsistent with the code classification
- **THEN** CI OK fails with an error naming the inconsistent state

#### Scenario: Red CI OK

- **WHEN** CI OK is red on a code pull request
- **THEN** the cause is infrastructure — the gate's external chain (pin mismatch, missing toolchain, timeout) or another required job — never a Python structural verdict, because partial ripwire graphs downgrade to COMMENT and land in the run's job summary

## MODIFIED Requirements

### Requirement: Structural gate invocation

Previously: the repository ran a standalone vibe-check structural-gate workflow on every pull request targeting `main`, invoking the reusable gate pinned by commit SHA — a merge including zero-dot-force/vibe-check#211 — with the release binary pinned via `with: version:` (`v0.5.0` at recording time) under `permissions: contents: read` with per-ref cancel-in-progress, and the gate concluded without failing the pull request.

The repository SHALL run the vibe-check structural gate as a job in `.github/workflows/ci.yml` on code pull requests targeting `main`, gated by `github.event_name == 'pull_request' && needs.scope.outputs.code == 'true'`. The job SHALL invoke the reusable gate pinned at the v0.7.0 tag pair — the `uses:` commit SHA `2a2b745db4e579cbda68513031f3e34cc0ec940b` with its `# v0.7.0` version comment, and `with: version: "v0.7.0"` — under `permissions: contents: read` only, with per-ref cancel-in-progress. Structural findings SHALL arrive in the run's job summary: the gate posts no pull-request comment, and Python ripwire graphs are always partial, so `diff --gate` downgrades the result to COMMENT.

#### Scenario: Pull request to main

- **WHEN** a code-classified pull request targeting `main` is opened or updated
- **THEN** the structural-gate job runs, writes its analysis to the run's job summary, and CI OK requires its result

#### Scenario: Chore pull request or push

- **WHEN** the pull request is chore-classified or the event is a push
- **THEN** the structural-gate job is skipped and CI OK requires `skipped`

### Requirement: Pin pair advances together

Previously: the `uses:` SHA and the `with: version:` pin moved together to the first vibe-check release including #211 (tracked in #86); until then dependabot kept vibe-check bumps out of its grouped actions updates and auto-merge skipped standalone vibe-check bumps so the pair never advanced alone.

The gate's two pins — the `uses:` workflow SHA with its `# vX.Y.Z` version comment and the `with: version:` release tag — SHALL name the same vibe-check release. An always-run coherence check in the required set SHALL enforce this: the `ci-ok` job SHALL compare the `# vX.Y.Z` comment on the `uses:` line with the `with: version:` value and SHALL fail CI OK on any mismatch, so a skewed pin pair can never merge — including a dependabot bump that advances the SHA and comment without the version pin.

#### Scenario: Skewed pin pair

- **WHEN** a change advances the `uses:` SHA and its `# vX.Y.Z` comment without moving `with: version:` (or vice versa)
- **THEN** the coherence check fails CI OK with an error naming the pin mismatch, and the pull request cannot merge

#### Scenario: Pin pair advances together

- **WHEN** a vibe-check release ships and the `uses:` SHA is bumped
- **THEN** the coherence check requires `with: version:` to name the same release, so the pins advance together by a person

## REMOVED Requirements

### Requirement: The gate never fails a pull request

**Reason:** #122 and PR #123 reverse the posture: CI OK — the repository's one required check — now requires the structural gate on code pull requests, so a gate failure blocks merge. The semantics this requirement guaranteed where they still hold are preserved by the modified and added requirements: Python ripwire graphs are always partial and `diff --gate` downgrades partial results to COMMENT, so structural verdicts still never fail the check, and a red CI OK still means workflow/infrastructure failure (pin mismatch, missing toolchain, timeout) — that failure now blocks merge deliberately instead of passing silently. The advisory posture itself — "SHALL NOT fail a pull request", "SHALL NOT be a required check" — no longer holds and is not reasserted anywhere.
