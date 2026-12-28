---
topic: ci-pinning
tier: draft
compiled_at: 2026-12-28T00:03:47Z
compiled_by: dewey-distill-auto
synthesis_model: gpt-6.2-sol
sources:
  - ci-pinning-20261201T023245-jay-flowers
  - ci-pinning-20261201T023246-jay-flowers
  - ci-pinning-20261201T023248-jay-flowers
---

# ci-pinning

## Permission boundaries and supply-chain review

A reusable-workflow pin bump cannot grant the callee more permissions than the caller grants at the job level. [ci-pinning-20261201T023245-jay-flowers] With workflow-level `permissions: {}` and an unchanged job-level grant, review what the new version does within that grant rather than whether the bump expands it. [ci-pinning-20261201T023245-jay-flowers]

## Pre-merge runtime evidence

The strongest runtime evidence comes from a green run of the exact new SHA: either main CI already uses it in a sibling caller, or a check on the bump PR runs it from the merge ref. [ci-pinning-20261201T023245-jay-flowers]

On a same-repo Dependabot PR, a `pull_request` caller runs the merge-ref copy of the caller, so a passing check exercises the new pin with the caller's unchanged permissions and inputs. [ci-pinning-20261201T023248-jay-flowers] A `pull_request_target` caller instead runs the base-branch copy, so its passing check does not validate the proposed pin. [ci-pinning-20261201T023248-jay-flowers]

## Dispatch-only callers

A caller triggered only by `workflow_dispatch` is not exercised by merge gates, so an automerged pin bump can reach main with its `with:` input contract unvalidated until the next dispatch. [ci-pinning-20261201T023246-jay-flowers] Use actionlint for a low-cost pre-merge check: it fetches the pinned remote workflow to validate the call. [ci-pinning-20261201T023246-jay-flowers]

At dispatch time, GitHub validates the reusable workflow's input and output contract and fails before side effects if the contract is invalid. [ci-pinning-20261201T023246-jay-flowers] If the bump breaks the contract, recovery is a one-line pin revert. [ci-pinning-20261201T023246-jay-flowers]
