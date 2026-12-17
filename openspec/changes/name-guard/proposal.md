## Why

PR #64 added `.github/workflows/name-guard.yml` — a 40-line executable CI workflow with its own trigger set, a failing check, a least-privilege permissions grant, and real design decisions (the detection pattern, the checked surfaces, the self-exclusion technique). It shipped without preceding spec artifacts. The constitution's Spec-First Development mandate covers configuration changes, and its exemption list is closed (typo corrections, comment-only changes, single-line formatting); an executable workflow qualifies for none of them. The review council flagged the gap as CRITICAL.

This change is the requested backfill: a minimal OpenSpec change recording the guard's enforcement contract — the pattern, the checked surfaces, the self-exclusion technique, the trigger set, the non-required status, and the accepted gaps — so the shipped workflow has the reviewable record the constitution requires. The workflow itself is unchanged.

## What Changes

- Adds `openspec/changes/name-guard/` (this change): proposal, design, tasks, and a `name-guard` capability spec recording the enforcement contract as shipped in PR #64 (commit fa96677).
- Documents the two checked surfaces (tracked-file content; pull-request title and body), the split pattern and why it cannot match its own stored form, the trigger set (`pull_request: opened/edited/synchronize/reopened` plus `push` to `main`), the deliberate signal-only (non-required) posture, and the accepted gaps (content-only scan; trigger scope).
- No changes to `.github/workflows/name-guard.yml` or any other workflow. No source, test, or protocol changes.

## Capabilities

### New Capabilities

- `name-guard`: a CI enforcement control that fails a workflow run when a disallowed name — a personal tool this repository deliberately does not name — appears in tracked file content or in a pull request's title or body, and passes otherwise.

### Modified Capabilities

None.

### Removed Capabilities

None.

## Impact

- `openspec/changes/name-guard/` — new spec artifacts (documentation only).
- `.github/workflows/name-guard.yml` — unchanged; this change documents it.
- The PR #64 review round tracks the guard's known defects as follow-up issues (fail-open error paths, SIGPIPE bypass on the PR-text check, missing concurrency group, single-separator pattern quantifier); this backfill records them as known limitations rather than silently assuming correctness.
- No analyzer code, protocol surface, coverage, or dependency changes.

## Constitution Alignment

- **Protocol Fidelity — PASS.** No JSON-RPC method, request, or response is touched; the guard is repository hygiene outside the analyzer protocol.
- **Detection Accuracy — PASS.** The backfill makes the guard's known under-matches (single-separator quantifier, content-only scan) explicit instead of silently assumed, and records the accepted gaps verbatim.
- **Python-Native Analysis — PASS.** No analysis code changes; the guard is a shell step over `git grep`/`grep` and never parses Python.
- **Testability — PASS.** The guard's exit contract and both check surfaces are documented as testable requirements in `specs/name-guard/spec.md`; its verification story is CI observation (the guard runs on every pull request event), not Python coverage.
- **Analysis Safety — PASS.** No analyzed-code path changes; the guard never executes analyzed source, and its only dependency is the already-in-use SHA-pinned `actions/checkout` step.
