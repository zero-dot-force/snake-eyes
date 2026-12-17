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

## 1. Name guard workflow (shipped in PR #64; recorded here retroactively)

- [x] 1.1 Add `.github/workflows/name-guard.yml`: `pull_request` (opened/edited/synchronize/reopened) and `push`-to-`main` triggers, `contents: read` permission, 5-minute timeout, SHA-pinned `actions/checkout@11d5960a326750d5838078e36cf38b85af677262` (v4.4.0) with `persist-credentials: false`
- [x] 1.2 Implement the two checks — tracked-file content via `git grep -n -I -i -E` and pull-request title/body via env-piped `grep -i -E -q` — against the split pattern (`'gh[-_ ]?h'` + `'ud'`), exiting non-zero on any match
- [x] 1.3 Scrub the disallowed name from the two distill workflow comment headers (`.github/workflows/dewey-distill.yml`, `.github/workflows/dewey-distill.yml.example`), leaving "an external dispatcher" phrasing

## 2. Spec backfill (this change)

- [x] 2.1 Add `openspec/changes/name-guard/proposal.md` recording the why, the capability, the impact, and constitution alignment
- [x] 2.2 Add `openspec/changes/name-guard/design.md` recording the enforcement contract: pattern, checked surfaces, self-exclusion technique, trigger set, signal-only posture, accepted gaps, and known-defect risks
- [x] 2.3 Add `openspec/changes/name-guard/specs/name-guard/spec.md` with the ADDED requirements for the `name-guard` capability
- [x] 2.4 Add `openspec/changes/name-guard/.openspec.yaml` (`schema: spec-driven`, `created: 2026-12-17`)
