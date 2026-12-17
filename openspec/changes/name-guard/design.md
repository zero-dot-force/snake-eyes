## Context

PR #64 scrubbed the last in-repo references to a personal tool from the two distill workflow comment headers (`.github/workflows/dewey-distill.yml` and `.github/workflows/dewey-distill.yml.example`, now describing "an external dispatcher watching for that label") and added `.github/workflows/name-guard.yml` to keep the name out. The workflow shipped without spec artifacts; the review council flagged that as a CRITICAL Spec-First violation and found four defects in the guard's check logic (issues #67–#70).

This change backfills the spec and records the hardened contract that fixes those defects: the guard fails closed on search errors, reads the PR text to the end so a match can't take SIGPIPE, declares a non-cancelling concurrency group, accepts any run of separators, and also checks file paths. The same workflow ships in every unbound-force and zero-dot-force repository; this repository is the one whose constitution requires the record.

## Goals / Non-Goals

### Goals

- Record the enforcement contract: the detection pattern, the checked surfaces, the exit-status handling, the self-exclusion technique, the trigger and concurrency settings, the non-required posture, and the accepted gaps.
- Fix the four defects the PR #64 review found (#67 fail-open file search, #68 SIGPIPE pass on the PR text, #69 missing concurrency group, #70 single-separator pattern).
- Close the file-name gap the review noted as an advisory.

### Non-Goals

- No wiring into required checks or CI aggregation; the signal-only posture stays deliberate (see Decisions).
- No scanning of issues, comments, releases, or branch names.
- No analyzer, protocol, or source changes.

## Decisions

### Decision: detection pattern

The guard greps case-insensitively (`-i`) for the extended regular expression `gh[-_[:space:]]*hud`: the tool's two halves with any run of `-`, `_`, or whitespace between them, including none.

*Rationale:* the name appears in prose and identifiers with varying separator conventions. `*` instead of `?` catches repeated separators (`--`, two spaces); `[:space:]` instead of a literal space catches tabs and other whitespace (#70). The class stays narrow enough not to match unrelated words.

### Decision: the pattern is stored split so the workflow cannot match itself

The workflow stores the pattern as the shell concatenation of two literals, `'gh[-_[:space:]]*h'` and `'ud'`. The stored form can't match: the character after `gh` in the literal is `[`, which is neither `h` nor a member of the separator class.

*Rationale:* the guard greps tracked files including its own workflow file. The same property lets this document quote both the stored form and the effective regex safely.

### Decision: three checked surfaces

1. **Tracked file content** — `git grep -n -I -i -E "$pattern"`; a match fails the run and lists the offending lines.
2. **Tracked file paths** — `git ls-files | grep -i -E "$pattern"`; a match fails the run and lists the paths.
3. **Pull request title and body** — `PR_TITLE` and `PR_BODY` (empty on `push` events) piped through `grep -i -E "$pattern" >/dev/null`; a match fails the run.

*Rationale:* these are the reintroduction vectors a pull request can carry. The path check closes the file-name advisory from the review. The PR text is passed through `env:` so pull-request-controlled text never becomes shell syntax.

### Decision: exit statuses are captured, and errors fail closed

Each search runs as `cmd || rc=$?` and a shared `check` function maps the status: `0` fails with "a disallowed name appears in …", `1` passes, anything else fails with "name guard search of … failed (exit N)". The PR-text `grep` runs without `-q`, so it reads its input to the end.

*Rationale:* inside `if cmd; then`, a search error (exit 2 or higher) took the no-match branch and reported green (#67, CS-006). With `grep -q`, a body past the 64 KiB pipe buffer let `printf` take SIGPIPE, and `pipefail` turned a match into a pass (#68). The `|| rc=$?` form also keeps Actions' `bash -e` from aborting a clean search, where `grep` exits 1.

### Decision: trigger set and concurrency

`pull_request` on `[opened, edited, synchronize, reopened]` plus `push` to `main`, with `concurrency: { group: ${{ github.workflow }}-${{ github.ref }}, cancel-in-progress: false }`.

*Rationale:* the pull request events cover every way a PR's text or head tree can change; the `push` leg scans post-merge content on `main`. The concurrency group satisfies CI-012 (#69). `cancel-in-progress` stays `false` on purpose: cancelling an in-flight failing run would erase its verdict, which would be a way around the guard.

### Decision: signal-only (non-required) posture

The guard is deliberately not part of the required-checks set; a red name-guard run does not block a merge that automation performs once required checks are green (dependabot-automerge, dewey scaffold pull requests). The workflow header states this.

*Rationale:* making it required is an org-level ruleset decision across every repository that carries the guard, not a property of this change.

### Decision: least privilege, pinned, bounded

`permissions: contents: read`; `actions/checkout` pinned by full SHA (11d5960a326750d5838078e36cf38b85af677262, v4.4.0) with `persist-credentials: false`; `timeout-minutes: 5`.

*Rationale:* CI-001, CI-011, and CI-020 from the CI convention pack.

## Risks / Trade-offs

- **Accepted gaps.** `git grep -I` skips binary files; issues, review comments, releases, and branch names are unchecked; a feature-branch push is unscanned until a pull request opens. They are accepted because the guard's purpose is the repository's tracked content and its pull request text, the highest-traffic vectors, at near-zero cost.
- **Signal-only.** A red run doesn't block an automated merge. Mitigated by the push-to-`main` leg, which turns `main` red if the name lands anyway.
- **Verification.** The guard has no unit tests in this Python project; its exit contract was exercised locally against a scratch repository (clean tree, content match, path match, a 300 KB body with the name at the end, and an unreadable repository) and is observed in CI on every pull request event.
