<!--
  [P] marks tasks eligible for parallel execution.
  Add [P] when a task: (a) touches different files from
  other [P] tasks in the group, (b) has no dependency
  on prior tasks in the group, and (c) can safely execute
  without ordering constraints.
  Do NOT add [P] when tasks modify the same file —
  parallel workers will cause merge conflicts.
  Tasks without [P] run sequentially first, then [P]
  tasks run in parallel.
-->

## 1. Name guard workflow (first shipped in PR #64; recorded here retroactively)

- [x] 1.1 Add `.github/workflows/name-guard.yml`: `pull_request` (opened/edited/synchronize/reopened) and `push`-to-`main` triggers, `contents: read` permission, 5-minute timeout, SHA-pinned `actions/checkout@11d5960a326750d5838078e36cf38b85af677262` (v4.4.0) with `persist-credentials: false`
- [x] 1.2 Implement the first two checks — tracked-file content via `git grep` and pull-request title/body via env-piped `grep` — against a split pattern, exiting non-zero on any match
- [x] 1.3 Scrub the disallowed name from the two distill workflow comment headers (`.github/workflows/dewey-distill.yml`, `.github/workflows/dewey-distill.yml.example`), leaving "an external dispatcher" phrasing

## 2. Spec backfill

- [x] 2.1 Add `openspec/changes/name-guard/proposal.md` recording the why, the capability, the impact, and constitution alignment
- [x] 2.2 Add `openspec/changes/name-guard/design.md` recording the enforcement contract
- [x] 2.3 Add `openspec/changes/name-guard/specs/name-guard/spec.md` with the ADDED requirements for the `name-guard` capability
- [x] 2.4 Add `openspec/changes/name-guard/.openspec.yaml` (`schema: spec-driven`, `created: 2026-12-17`)

## 3. Harden the guard (review findings #67–#70)

- [ ] 3.1 Capture each search's exit status and fail on statuses other than 0 and 1, through one shared `check` function (#67)
- [ ] 3.2 Drop `-q` from the PR-text `grep` so it reads to the end and `printf` can't take SIGPIPE (#68)
- [ ] 3.3 Add a `concurrency` group per workflow and ref with `cancel-in-progress: false` (#69)
- [ ] 3.4 Widen the pattern to `'gh[-_[:space:]]*h'` + `'ud'` (#70)
- [ ] 3.5 Add the tracked-path check via `git ls-files`
- [ ] 3.6 State the scope, the signal-only posture and the fail-closed behavior in the workflow header
- [ ] 3.7 Verify locally against a scratch repository (clean, content match, path match, long body, unreadable repo) and run `actionlint`
