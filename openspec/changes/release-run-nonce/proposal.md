## Why

PR #76 added an optional `nonce` dispatch input and a `run-name` template to `.github/workflows/release.yml` — a behavior-altering change to release configuration — without a preceding spec artifact. The constitution's Spec-First Development mandate covers configuration changes, and its exemption list is closed (typo corrections, comment-only changes, single-line formatting); a new dispatch input plus a run-name template qualifies for none of them. The review council flagged the gap as CRITICAL.

The underlying need is operational: the `publish` job waits on the protected `release` environment's review, and a dispatcher that wants to approve the deployment of the run it started — and no other run dispatched at the same moment — needs to tell its run apart. Matching on commit and creation time alone can't do that.

This change is the requested backfill: a minimal OpenSpec change recording the run-naming contract — the optional `nonce` input, the run-name format, the nonce's non-secret, locator-only role, and the release-pipeline invariants the change leaves untouched — so the workflow has the reviewable record the constitution requires.

## What Changes

- Adds `openspec/changes/release-run-nonce/` (this change): proposal, design, tasks, and a `release-pipeline` capability delta recording the run-naming contract.
- Documents the dispatch contract as shipped in PR #76: the optional `nonce` input (`required: false`, `type: string`, `default: ""`), the `run-name: release ${{ inputs.tag }} ${{ inputs.nonce }}` template, and the header comment describing the dispatcher path.
- Records the invariants that do not move: the concurrency group stays keyed on the workflow name (same-tag dispatches still serialize), the `release` environment keeps its required reviewer, and the PyPI trusted-publisher binding (this repository, this file, the `release` environment) is unaffected because run names and dispatch inputs are invisible to the OIDC claims PyPI verifies.
- No workflow, source, test, or protocol changes: the workflow change itself is PR #76, already on the branch under review.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `release-pipeline`: the `workflow_dispatch` contract gains an optional `nonce` input, and the workflow gains a run name rendered from the tag and nonce. Added as a new requirement under the existing capability; the trigger, preflight, publish, permissions, and environment requirements from `openspec/changes/pypi-release` are unchanged by this change.

### Removed Capabilities

None.

## Impact

- `openspec/changes/release-run-nonce/` — new spec artifacts (documentation only).
- No analyzer code, protocol surface, coverage, or dependency changes.
- The three LOW documentation-precision findings from the PR #76 council review (forgeability wording, the empty-nonce trailing space, a nonce length/charset bound) are recorded as accepted follow-ups in `design.md` and tracked as GitHub issues, not changed here.

## Constitution Alignment

- **Protocol Fidelity — PASS.** No JSON-RPC method, request, or response is touched; run naming is release-operations surface outside the analyzer protocol.
- **Detection Accuracy — PASS.** No detection logic changes; the change records an operational contract only.
- **Python-Native Analysis — PASS.** No analysis code changes; the change never parses Python.
- **Testability — PASS.** The run-naming contract is documented as testable requirements in `specs/release-pipeline/spec.md`; its verification story is `actionlint` on the modified workflow plus observing a dispatched run's name in the Actions list, not Python coverage.
- **Analysis Safety — PASS.** No analyzed-code path changes; the workflow never executes analyzed source, and no dependency is added.
