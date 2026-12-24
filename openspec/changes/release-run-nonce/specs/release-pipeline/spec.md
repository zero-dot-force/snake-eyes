## ADDED Requirements

### Requirement: Release run naming with an optional nonce input

The `release` workflow's `workflow_dispatch` contract SHALL accept an optional `nonce` input (`required: false`, `type: string`, `default: ""`) alongside the required `tag` input, and the workflow SHALL render its run name from the template `release ${{ inputs.tag }} ${{ inputs.nonce }}` via the `run-name` key. The nonce SHALL NOT be treated as a secret or as an authenticator: it exists only so a dispatcher can locate its own run by the run name (`display_title`) when multiple dispatches of the same tag are in flight, and approvals SHALL continue to key on the dispatching actor, the preflight-validated tag, and the commit. The concurrency group SHALL remain keyed on the workflow name (`group: ${{ github.workflow }}`) so same-tag dispatches continue to serialize with `cancel-in-progress: false`, and the `release` environment's required-reviewer protection and the PyPI trusted-publisher binding SHALL be unaffected by run naming.

#### Scenario: Dispatch with tag and nonce
- **WHEN** a dispatcher triggers `workflow_dispatch` with `tag` and a `nonce` value
- **THEN** the run's name is `release <tag> <nonce>` and the dispatcher can find its run by that name in the Actions list

#### Scenario: Dispatch by hand without a nonce
- **WHEN** a maintainer triggers `workflow_dispatch` with only a `tag`
- **THEN** the workflow accepts the dispatch with the nonce defaulted to `""`, and the run name renders from the template with the separator space in place

#### Scenario: Same-tag dispatches still serialize
- **WHEN** two dispatches carrying the same tag are in flight
- **THEN** the concurrency group — keyed on the workflow name, not the run name — runs them serially with `cancel-in-progress: false`

#### Scenario: Re-run keeps the nonce match
- **WHEN** a failed run is re-run
- **THEN** the run keeps its run number, run name, and original dispatch inputs, so the nonce match still identifies it

#### Scenario: Run naming is invisible to trusted publishing
- **WHEN** the publish job requests its OIDC token from PyPI's trusted publisher
- **THEN** the publisher's registered binding (this repository, `release.yml`, the `release` environment) is unchanged by the run name or the nonce input, and no re-registration is needed
