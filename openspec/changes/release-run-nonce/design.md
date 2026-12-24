## Context

PR #76 added an optional `nonce` input and a `run-name` template to `.github/workflows/release.yml`. The workflow's `publish` job waits on the protected `release` environment's review — the one human approval in a release — and when two dispatches of the same tag are in flight at the same moment (for example, an automated dispatcher and a by-hand dispatch of the same commit), matching on commit and creation time alone cannot tell them apart. A dispatcher that wants to approve the deployment of the run it started needs a locator for its own run. The change shipped without spec artifacts; the review council flagged that as a CRITICAL Spec-First violation. This change backfills the record.

## Goals / Non-Goals

### Goals

- Record the run-naming contract as shipped: the optional `nonce` input (`required: false`, `type: string`, `default: ""`), the `run-name: release ${{ inputs.tag }} ${{ inputs.nonce }}` template, and the header comment describing the dispatcher path.
- Record that the nonce is not a secret and not an authenticator: it only names the run so a dispatcher can find it by `display_title`.
- Record the invariants the change preserves: the concurrency group, the protected `release` environment, and the PyPI trusted-publisher binding.

### Non-Goals

- No validation of the nonce (length, charset, entropy) at dispatch time; the input description is the dispatcher's contract for now.
- No changes to the `tag` input, the concurrency group, the environment protection, or the trusted-publisher registration.
- No analyzer, protocol, or source changes.

## Decisions

### Decision: optional `nonce` input with an empty default

The `workflow_dispatch` trigger gains a `nonce` input: `required: false`, `type: string`, `default: ""`, with a description naming it as a dispatcher's random ID for the run.

*Rationale:* optionality with an empty default keeps every existing dispatch path unchanged — a by-hand `gh workflow run release.yml -f tag=v0.2.2` works exactly as before (CI-030, CI-031 from the CI convention pack). The nonce carries no authority; it exists only to disambiguate concurrent dispatches of the same tag.

### Decision: the run name renders from the tag and the nonce

`run-name: release ${{ inputs.tag }} ${{ inputs.nonce }}` — the run's display title is `release <tag> <nonce>`, and a dispatcher finds its run by that name.

*Rationale:* the run name is the only dispatcher-visible surface that distinguishes two dispatches of the same tag in the Actions list. GitHub renders the template literally: with the nonce omitted, the template's separator space remains, so a by-hand dispatch displays as `release v0.2.2 ` — trailing space included. GitHub documents no trimming for run names, and only a wholly-whitespace name falls back to event defaults, which `release <tag> ` never is. The impact is cosmetic — the dispatcher always sends a nonce, which terminates the template — and the PR #76 council review tracks it as a LOW follow-up.

### Decision: the nonce is a locator, never an authenticator

The nonce is not a secret. Anyone with `workflow_dispatch` rights can send the same tag and nonce, producing a byte-identical run name; an empty or whitespace nonce makes collisions trivial. The approval gate is untouched: the human reviewer in the `release` environment still checks the dispatching actor, the preflight-validated tag, and the commit, and the immutable-tag ruleset still holds. A run name proves nothing; it only locates.

*Rationale:* saying so in the record prevents a future approver from treating a matching run name as proof of identity. The council review tracks a wording follow-up for the workflow header comment (LOW).

### Decision: nothing else moves

The concurrency group stays `group: ${{ github.workflow }}` — it resolves to the workflow name (`release`), not the run name, so same-tag dispatches still serialize with `cancel-in-progress: false`, which is exactly the disambiguation window the nonce serves. The `release` environment keeps its required reviewer. PyPI's trusted publisher names this repository, this file (`release.yml`), and the `release` environment; run names and dispatch inputs are invisible to the OIDC claims PyPI verifies, so no publisher re-registration is needed. A run re-run keeps its run number, `display_title`, and original dispatch inputs, so a nonce match survives re-running a failed run.

*Rationale:* keying the concurrency group off the run name would silently break serialization; re-registering the publisher would be forced only if the publish step moved out of this file. Neither happens.

## Risks / Trade-offs

- **Accepted follow-ups (LOW, tracked as issues from the PR #76 review).** The header comment states non-secrecy but not the locator-not-authenticator boundary; the empty-nonce trailing space contradicts the PR body's exact-string claim; the nonce has no documented length or charset bound even though the run name is its only carrier (GitHub documents no run-name length cap and the Actions list visually truncates long names). None blocks the release pipeline; all three are queued as follow-up issues rather than folded into this backfill.
- **Co-change pair.** The run-name format is stated in both the header comment and the `run-name` expression. No CI check can catch their drift; a silent format change would break a dispatcher's run lookup. The pairing is recorded here so a future change treats them as one unit.
- **Verification.** The contract has no unit tests in this Python project; the workflow is validated with `actionlint` and the run name is observed in the Actions list on dispatch, per `tasks.md`.
