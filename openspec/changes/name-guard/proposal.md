## Why

PR #64 added `.github/workflows/name-guard.yml` — a 40-line executable CI workflow with its own trigger set, a failing check, a least-privilege permissions grant, and real design decisions (the detection pattern, the checked surfaces, the self-exclusion technique). It shipped without preceding spec artifacts. The constitution's Spec-First Development mandate covers configuration changes, and its exemption list is closed (typo corrections, comment-only changes, single-line formatting); an executable workflow qualifies for none of them. The review council flagged the gap as CRITICAL.

This change is the requested backfill: a minimal OpenSpec change recording the guard's enforcement contract — the pattern, the checked surfaces, the self-exclusion technique, the trigger set, the non-required status, and the accepted gaps — so the workflow has the reviewable record the constitution requires. It also hardens the guard against the four defects the review found (issues #67–#70), so the record describes a guard that fails closed.

## What Changes

- Adds `openspec/changes/name-guard/` (this change): proposal, design, tasks, and a `name-guard` capability spec recording the enforcement contract.
- Documents the three checked surfaces (tracked-file content, tracked-file paths, pull-request title and body), the split pattern and why it cannot match its own stored form, the trigger set and concurrency group, the deliberate signal-only (non-required) posture, and the accepted gaps.
- Hardens `.github/workflows/name-guard.yml`: search errors fail the run (#67), the PR-text check reads to the end so a match can't pass on SIGPIPE (#68), a non-cancelling concurrency group (#69), a pattern that accepts any run of separators (#70), and a tracked-path check.
- No source, test, or protocol changes.

## Capabilities

### New Capabilities

- `name-guard`: a CI enforcement control that fails a workflow run when a disallowed name — a personal tool this repository deliberately does not name — appears in tracked file content or paths, or in a pull request's title or body, and passes otherwise.

### Modified Capabilities

None.

### Removed Capabilities

None.

## Impact

- `openspec/changes/name-guard/` — new spec artifacts (documentation only).
- `.github/workflows/name-guard.yml` — hardened as above; it stays a non-required check.
- Closes issues #67, #68, #69 and #70.
- No analyzer code, protocol surface, coverage, or dependency changes.

## Constitution Alignment

- **Protocol Fidelity — PASS.** No JSON-RPC method, request, or response is touched; the guard is repository hygiene outside the analyzer protocol.
- **Detection Accuracy — PASS.** The guard now catches repeated separators and file paths, and records its remaining accepted gaps (binary content, trigger scope) explicitly.
- **Python-Native Analysis — PASS.** No analysis code changes; the guard is a shell step over `git grep`/`grep` and never parses Python.
- **Testability — PASS.** The guard's exit contract and all three check surfaces are documented as testable requirements in `specs/name-guard/spec.md`; its verification story is a local scratch-repository run of every exit path plus CI observation (the guard runs on every pull request event), not Python coverage.
- **Analysis Safety — PASS.** No analyzed-code path changes; the guard never executes analyzed source, and its only dependency is the already-in-use SHA-pinned `actions/checkout` step.
