---
topic: ci-pinning
tier: draft
compiled_at: 2026-12-29T13:33:46Z
compiled_by: dewey-distill-auto
synthesis_model: gpt-6.2-sol
sources:
  - ci-pinning-20261201T023245-jay-flowers
  - ci-pinning-20261201T023246-jay-flowers
  - ci-pinning-20261201T023248-jay-flowers
  - ci-pinning-20261226T164734-jay-flowers
  - ci-pinning-20261226T223333-jay-flowers
  - ci-pinning-20261226T225907-jay-flowers
  - ci-pinning-20261227T214818-jay-flowers
  - ci-pinning-20261227T214819-jay-flowers
  - ci-pinning-20261227T220802-jay-flowers
  - ci-pinning-20261227T220805-jay-flowers
  - ci-pinning-20261227T220807-jay-flowers
  - ci-pinning-20261227T230026-jay-flowers
  - ci-pinning-20261227T230031-jay-flowers
  - ci-pinning-20261227T230037-jay-flowers
---

# ci-pinning

## Permission boundaries and supply-chain review

A reusable-workflow pin bump cannot grant the callee more permissions than the caller grants at the job level. [ci-pinning-20261201T023245-jay-flowers] With workflow-level `permissions: {}` and an unchanged job-level grant, review what the new version does within that grant rather than whether the bump expands it. [ci-pinning-20261201T023245-jay-flowers]

## Pre-merge runtime evidence

The strongest runtime evidence comes from a green run of the exact new SHA: either main CI already uses it in a sibling caller, or a check on the bump PR runs it from the merge ref. [ci-pinning-20261201T023245-jay-flowers]

On a same-repo Dependabot PR, a `pull_request` caller runs the merge-ref copy of the caller, so a passing check exercises the new pin with the caller's unchanged permissions and inputs. [ci-pinning-20261201T023248-jay-flowers] A `pull_request_target` caller instead runs the base-branch copy, so its passing check does not validate the proposed pin. [ci-pinning-20261201T023248-jay-flowers]

For a two-pin caller, a green run of the proposed pair proves it is consumable, not that both pins identify the same release: `uses:` can resolve any commit SHA, and the callee checksum-verifies only the binary selected by `with: version:`. [ci-pinning-20261227T214819-jay-flowers]

## Dispatch-only callers

A caller triggered only by `workflow_dispatch` is not exercised by merge gates, so an automerged pin bump can reach main with its `with:` input contract unvalidated until the next dispatch. [ci-pinning-20261201T023246-jay-flowers] Use actionlint for a low-cost pre-merge check: it fetches the pinned remote workflow to validate the call. [ci-pinning-20261201T023246-jay-flowers]

At dispatch time, GitHub validates the reusable workflow's input and output contract and fails before side effects if the contract is invalid. [ci-pinning-20261201T023246-jay-flowers] If the bump breaks the contract, recovery is a one-line pin revert. [ci-pinning-20261201T023246-jay-flowers]

## Keeping workflow and version pins in sync

A reusable-workflow `uses:` ref cannot be parameterized, so a commit-SHA workflow pin and a tag-pinned `with: version:` input occupy two separate text locations in the same file. [ci-pinning-20261226T164734-jay-flowers, ci-pinning-20261227T230037-jay-flowers] Dependabot's GitHub Actions updater advances the `uses:` SHA and its release-version comment, but never the `with: version:` input, so every upstream release can recreate the skew. [ci-pinning-20261227T214818-jay-flowers, ci-pinning-20261227T220802-jay-flowers] An org-package automerge policy that waits only for required checks can merge the half-bump even if a non-required advisory gate would flag it. [ci-pinning-20261226T164734-jay-flowers]

To preserve a move-together policy, track the coordinated update and move both pins in one human commit; enforce the policy with an automerge exclusion or a required coherence check rather than relying on the tracker alone. [ci-pinning-20261226T164734-jay-flowers, ci-pinning-20261227T220802-jay-flowers] For an automerge exclusion, leave the dependency out of Dependabot groups so it gets standalone PRs whose branch slugs retain the repository name, then guard automerge on both the author and the repository-name substring in the branch. [ci-pinning-20261226T223333-jay-flowers] The group exclusion is load-bearing: grouped PR titles are generic, so the guard alone is not a reliable substitute. [ci-pinning-20261226T223333-jay-flowers]

Treat those protections as standing policy, not scaffolding to remove after the first coordinated bump. [ci-pinning-20261227T214818-jay-flowers] Write comments and specs to reflect that policy; when closing the move tracker, record the decision to keep the protections and remove any checklist item or wording that says to retire them once the pins move. [ci-pinning-20261227T214818-jay-flowers]

## Replacing automerge protections with a required check

A required aggregation check that runs the callee on the exact proposed pair can make the group exclusion and automerge guard redundant for incompatible pairs, provided the check actually exercises the bump PR. [ci-pinning-20261227T220805-jay-flowers, ci-pinning-20261227T220802-jay-flowers] Runtime validation alone can still let a compatible but mismatched pair auto-merge, and scope classification can skip the callee on a bump PR altogether; the caller repository cannot verify that classification. [ci-pinning-20261227T220805-jay-flowers, ci-pinning-20261227T220802-jay-flowers] If the policy intentionally accepts compatible skew, document that residual risk and name the version-sync owner when removing the protections; update the maintenance rule wherever it was documented so it no longer promises an unenforced invariant. [ci-pinning-20261227T220805-jay-flowers, ci-pinning-20261227T220807-jay-flowers]

To retire both protections while preserving the move-together policy, make the consistency assertion the first step of the single required `always()` aggregation job, before any event-class branching, so it runs even when the classifier routes the bump to the chore path. [ci-pinning-20261227T230026-jay-flowers, ci-pinning-20261227T230037-jay-flowers] Require the version comment to be present and match the version input. [ci-pinning-20261227T220802-jay-flowers, ci-pinning-20261227T230026-jay-flowers] This catches Dependabot's SHA-plus-comment bumps, but it checks only that the two release labels agree: a manual SHA bump with a stale comment can still pass. [ci-pinning-20261227T230031-jay-flowers] Verifying that the SHA is the commit the tag resolves to remains a pin-setting review duty under CI-002; record the derivation in the PR with `git rev-parse <tag>^{commit}` output or the release API response. [ci-pinning-20261227T230031-jay-flowers, ci-pinning-20261227T214819-jay-flowers]

## Release gates and inherited coverage

The jflowers/ship tag-release preflight treats `ci_checks` entries as check-run names that must be green. [ci-pinning-20261226T225907-jay-flowers] Naming a matrix leg such as `test (3.11)` therefore requires its job to pass, including per-module coverage gates defined only in `ci.yml`. [ci-pinning-20261226T225907-jay-flowers] A release-gate workflow pin bump preserves this coverage enforcement when `with: ci_checks:` is unchanged and the named check runs still exist on head. [ci-pinning-20261226T225907-jay-flowers]

In upstream v0.14.x, commit-selection changes apply to every caller: the gate releases the newest green commit and refuses a HEAD whose checks are still running or never ran. [ci-pinning-20261226T225907-jay-flowers] The change that stops treating an unacquired macOS job as a failure applies only to callers that omit `ci_checks`. [ci-pinning-20261226T225907-jay-flowers] For pre-merge contract validation, actionlint fetches the pinned remote workflow and exits successfully on a clean bump. [ci-pinning-20261226T225907-jay-flowers]
