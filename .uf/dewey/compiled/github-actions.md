---
topic: github-actions
tier: draft
compiled_at: 2026-12-29T13:34:16Z
compiled_by: dewey-distill-auto
synthesis_model: gpt-6.2-sol
sources:
  - github-actions-20261201T023250-jay-flowers
  - github-actions-20261217T153612-jay-flowers
  - github-actions-20261217T153613-jay-flowers
  - github-actions-20261217T153616-jay-flowers
  - github-actions-20261217T153616-jay-flowers-2
  - github-actions-20261224T213944-jay-flowers
  - github-actions-20261227T220803-jay-flowers
  - github-actions-20261227T220803-jay-flowers-2
  - github-actions-20261227T220808-jay-flowers
  - github-actions-20261227T230031-jay-flowers
---

# github-actions

## Shared reusable-workflow pins

GitHub Actions cannot share a ref across workflow files, so use a Dependabot group scoped to first-party reusable-workflow pins to keep multiple `uses:` references to the same upstream in sync. [github-actions-20261201T023250-jay-flowers] Pair the group with an automerge workflow that rebase-merges only patch and minor updates, and only after the required checks pass. [github-actions-20261201T023250-jay-flowers]

## Required checks and reusable workflows

A red check does not block a merge unless the branch ruleset requires it or a required aggregation job enforces its result; Dependabot and scaffold bots that merge when required checks are green can otherwise merge past it. [github-actions-20261217T153616-jay-flowers-2]

Use an `if: always()` aggregation job such as `ci-ok`, with a truth table that specifies when each dependency must run and when it may skip. [github-actions-20261227T220803-jay-flowers-2] Compare results to the exact expected literal: `success` when a job should run, or `skipped` when it should not, with no catch-all pass. [github-actions-20261227T220803-jay-flowers-2, github-actions-20261227T230031-jay-flowers] This makes failures, cancellations, and unexpected skips fail the required check, and exposes drift between a job’s run condition and the aggregator’s expectations. [github-actions-20261227T220803-jay-flowers-2, github-actions-20261227T230031-jay-flowers] A negative test such as `!= failure` can silently accept cancellation and unblock a merge. [github-actions-20261227T230031-jay-flowers]

A job-level `uses:` call cannot specify `timeout-minutes`; the callee’s jobs use their own timeouts or GitHub’s 360-minute default. [github-actions-20261227T220803-jay-flowers] Before making the call a hard merge dependency, verify the callee’s job timeouts at the pinned SHA and document the runtime bound and how to re-push to clear a stuck concurrency run in the caller’s external-chain documentation. [github-actions-20261227T220803-jay-flowers]

When folding a standalone reusable-workflow caller into the consumer’s `ci.yml`, keep both the calling job ID and the callee’s job name unchanged to preserve the check-run name and its required-check and branch-protection references. [github-actions-20261227T220808-jay-flowers]

## Bash policy guards

In a Bash `if cmd; then` condition, `errexit` does not fire and every nonzero exit status takes the false branch. [github-actions-20261217T153612-jay-flowers] A guard using `git grep` or `grep` must treat exit 0 as a match, exit 1 as a clean no-match result, and exit 2 or higher as a tool error that fails the check. [github-actions-20261217T153612-jay-flowers]

With `set -o pipefail`, a pipeline ending in `grep -q` can report exit 141 even when a match exists: the matcher exits early, and an upstream writer still sending data receives SIGPIPE. [github-actions-20261217T153613-jay-flowers] For untrusted or variable-size input, use a full-read `grep` with output redirected to `/dev/null`, or pass the input through a here-string instead of a pipeline. [github-actions-20261217T153613-jay-flowers]

If a forbidden-name guard scans its own source, split the regex literal into adjacent shell strings, as in `pattern='gh[-_ ]?h''ud'`, so the source does not match itself while the assembled regex still catches separator variants under case-insensitive matching. [github-actions-20261217T153616-jay-flowers]

## Dispatch run names

GitHub Actions interpolates `run-name` textually, so omitting an optional `workflow_dispatch` input with `default: ""` leaves any literal separator in the template; for example, `run-name: release ${{ inputs.tag }} ${{ inputs.nonce }}` renders `release <tag> ` with a trailing space when the nonce is omitted. [github-actions-20261224T213944-jay-flowers] GitHub documents a fallback to the event default for whitespace-only names, but does not document trimming or a run-name length cap. [github-actions-20261224T213944-jay-flowers] Keep the explicit empty default so the `inputs` context supplies a defined string. [github-actions-20261224T213944-jay-flowers] If a consumer exact-matches `display_title`, pin the empty-case rendering or put the separator inside the conditional suffix so it appears only when the optional input is nonempty. [github-actions-20261224T213944-jay-flowers]
