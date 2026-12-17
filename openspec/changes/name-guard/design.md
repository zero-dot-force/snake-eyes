## Context

PR #64 scrubbed the last in-repo references to a personal tool from the two distill workflow comment headers (`.github/workflows/dewey-distill.yml` and `.github/workflows/dewey-distill.yml.example`, now describing "an external dispatcher watching for that label") and added `.github/workflows/name-guard.yml` to keep the name out. The workflow shipped without spec artifacts; the review council flagged that as a CRITICAL Spec-First violation, and this change is the requested backfill. Nothing about the guard changes here — this document records the enforcement contract exactly as shipped at commit fa96677.

The guard as shipped:

```yaml
name: Name guard
on:
  pull_request:
    types: [opened, edited, synchronize, reopened]
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  name-guard:
    name: Name guard
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4.4.0
        with:
          persist-credentials: false
      - name: Check files and the PR text
        env:
          PR_TITLE: ${{ github.event.pull_request.title }}
          PR_BODY: ${{ github.event.pull_request.body }}
        run: |
          set -uo pipefail
          pattern='gh[-_ ]?h''ud'
          status=0
          if git grep -n -I -i -E "$pattern"; then
            echo "::error::a disallowed name appears in the files listed above"
            status=1
          fi
          if printf '%s\n%s\n' "${PR_TITLE:-}" "${PR_BODY:-}" | grep -i -E -q "$pattern"; then
            echo "::error::a disallowed name appears in the pull request title or body"
            status=1
          fi
          exit "$status"
```

## Goals / Non-Goals

### Goals

- Record the enforcement contract for the shipped guard: the detection pattern, the checked surfaces, the self-exclusion technique, the trigger set, the non-required (signal-only) posture, and the accepted gaps.
- Give the constitution's Spec-First mandate its reviewable artifact for the workflow PR #64 shipped.
- Record the known defects as known limitations with their follow-up issues from the PR #64 review round, so the contract describes what shipped rather than what was intended.

### Non-Goals

- No change to the guard's behavior, pattern, or triggers — the four known defects (fail-open error paths, SIGPIPE bypass on the PR-text check, missing concurrency group, single-separator quantifier) are tracked as follow-up issues, not fixed here.
- No expansion of the checked surfaces or trigger scope; the accepted gaps stay accepted and documented.
- No wiring into required checks or CI aggregation; the signal-only posture stays deliberate (see Decisions).
- No analyzer, protocol, or source changes.

## Decisions

### Decision: detection pattern

The guard greps case-insensitively (`-i`) for the extended regular expression `gh[-_ ]?hud`: the disallowed tool's name with an optional single separator (`-`, `_`, or space) between its two halves.

*Rationale:* the name appears in prose and identifiers with varying separator conventions; a single character class covers the observed forms without matching unrelated words. Known under-match: `?` allows at most one separator, so repeated separators (for example two spaces or `--`) slip through — tracked as a follow-up issue from the review round.

### Decision: the pattern is stored split so the workflow cannot match itself

The workflow stores the pattern as the shell concatenation of two literals, `'gh[-_ ]?h'` and `'ud'`. The stored form is self-excluding for two independent reasons: the first character after `gh` in the literal is `[`, which the effective regex can never match at that position (`[` is neither the literal `h` nor a member of the class `[-_ ]`), and the concatenation writes the two halves as separate shell tokens so no single quoted literal in the file spells the full pattern.

*Rationale:* the guard greps tracked files including its own workflow file. The split form keeps the file self-excluding even when the stored form is quoted in documentation — this design document quotes it safely for the same reason.

### Decision: two checked surfaces

1. **Tracked file content** — `git grep -n -I -i -E "$pattern"` over the checked-out tree; a match fails the run and lists the offending lines.
2. **Pull request title and body** — `PR_TITLE` and `PR_BODY` (empty on `push` events) piped through `grep -i -E -q`; a match fails the run.

*Rationale:* these are the two reintroduction vectors the scrub addressed. Accepted scope limits: `git grep -I` skips binary files, and file *names* are never checked — the header comment's "appears in a tracked file" means file *content* (recorded as an accepted gap; a `git ls-files` companion check is a follow-up option). On `push` events the PR-text check silently no-ops because both variables are empty.

### Decision: trigger set

`pull_request` on `[opened, edited, synchronize, reopened]` plus `push` to `main`.

*Rationale:* the pull request events cover every way a PR's text or head tree can change — `edited` catches title and body edits after open, `synchronize` catches new pushes to the head. The `push` leg scans post-merge content on `main`. Accepted scope limits: issues, review comments, releases, and branch names are unchecked; a feature-branch push is unscanned until a pull request opens.

### Decision: signal-only (non-required) posture

The guard is deliberately not part of the required-checks set; a red name-guard run does not block a merge that automation performs once required checks are green (dependabot-automerge, dewey scaffold pull requests).

*Rationale:* PR #64 documents the non-required posture as deliberate. Wiring the guard into the required-checks ruleset or folding it into `ci.yml`'s CI OK aggregation is an enforcement decision tracked as a follow-up issue from the review round, not a property of this backfill.

### Decision: least privilege, pinned, bounded

`permissions: contents: read`; `actions/checkout` pinned by full SHA (11d5960a326750d5838078e36cf38b85af677262, v4.4.0) with `persist-credentials: false`; `timeout-minutes: 5`.

*Rationale:* CI-001, CI-011, and CI-020 from the CI convention pack.

## Risks / Trade-offs

- **Known defect — fail-open error paths.** Inside `if cmd; then`, errexit never fires in condition position, so a `git grep` scan error (exit ≥ 2) takes the no-match branch and a broken scan reports green, violating CS-006. Tracked as a follow-up issue; the review's suggested fix captures the exit code explicitly and fails on `≥ 2`.
- **Known defect — SIGPIPE bypass on the PR-text check.** `grep -q` exits at the first match; if `printf` is still writing beyond the pipe buffer it takes SIGPIPE (141) and `pipefail` flips the `if` to the false branch — a detected match can pass green. Tracked as a follow-up issue.
- **Missing concurrency group (CI-012).** Every pull request edit stacks a fresh run; the suggested fix uses `cancel-in-progress: false` deliberately so an in-flight failing verdict is never erased. Tracked as a follow-up issue.
- **Accepted gaps are enforcement blind spots, not bugs.** The content-only scan and the trigger scope (see Decisions) mean some surfaces can carry the name unscanned. They are accepted because the guard's purpose is to keep the name out of *this* repository's tracked content and its pull request text — the highest-traffic vectors — at near-zero cost; broader coverage is a follow-up decision, not a shipped property.
