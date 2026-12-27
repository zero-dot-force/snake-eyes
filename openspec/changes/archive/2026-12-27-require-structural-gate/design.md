## Context

PR #123 (per #122) moves the structural gate into `.github/workflows/ci.yml` and makes `CI OK` require it, reversing the advisory posture the `structural-gate` backfill recorded for PR #84's gate. This change is the spec record for the flip: its delta supersedes the backfill's reversed requirements, the backfill archives, and this change archives in turn so the spec of record matches the shipped configuration.

## Goals / Non-Goals

### Goals

- Record the required-via-CI-OK posture: `GATE=success` required on code pull requests, `GATE=skipped` required otherwise, any other state fails CI OK.
- Record code-PR-only execution and the v0.7.0 tag pair on the `uses:` line and `with: version:`.
- Record pin-pair coherence enforcement in the required set, replacing the removed dependabot/automerge guards.
- Preserve the Python COMMENT semantics: partial ripwire graphs downgrade to COMMENT, structural verdicts never fail the check, and red means infrastructure.
- Leave the spec of record matching the shipped configuration.

### Non-Goals

- No threshold tightening: the tighten-only overrides stay commented at the protected defaults.
- No fork-PR exclusion decision: #87 stays open.
- No callee runtime-bound documentation and no in-repo truth-table harness: both are filed as follow-up issues from the PR #123 review.
- No branch-protection changes: CI OK remains the one required check.
- No analyzer, protocol, or source changes.

## Decisions

### Decision: required via CI OK, not via branch protection

The `structural-gate` job is never itself a required check. `CI OK` — the one required check — aggregates the needed jobs' results: on code pull requests it requires `GATE=success`; on chore pull requests and pushes it requires `GATE=skipped`; any other state fails.

*Rationale:* #122 asks for exactly this shape. A skipped gate (chore PRs, pushes) must not block, and a `uses:`-level job cannot carry required-check semantics; the always-run `ci-ok` truth table encodes the distinction while branch protection stays at a single required check.

### Decision: pin coherence enforced in the required set

PR #123 removes the dependabot group exclusion and the automerge vibe-check guard — until now the only mechanisms forcing a human into the pin-bump loop. vibe-check is own-org, cooldown-exempt, and automerge-eligible, so the next release would auto-merge a skewed pair (workflow vX with binary v0.7.0). The replacement is an always-run coherence check inside `ci-ok`: compare the `# vX.Y.Z` comment on the `uses:` line with the `with: version:` value and fail CI OK on mismatch.

*Rationale:* everything outside the required set is bypassable. The check also runs when pr-scope classifies a dependabot bump PR as chore (test and gate skipped), so a lone SHA bump cannot merge even then.

### Decision: posture reversed, semantics preserved

REMOVED "The gate never fails a pull request": the gate's result now gates merge. The Python partial-to-COMMENT downgrade still holds — structural verdicts arrive in the run's job summary and never fail the check — so a red CI OK still means infrastructure failure (pin mismatch, missing toolchain, timeout); that failure now blocks merge deliberately instead of passing silently.

*Rationale:* a broken external chain should block merge, not post silently. The red-icon semantics are unchanged; only the merge consequence changed.

### Decision: archive both changes

The superseded backfill is complete and its advisory assertions describe the state PR #84 shipped, so it archives, creating `openspec/specs/structural-gate/spec.md`. This change records work already shipped on the PR #123 branch, so it archives in turn, leaving the spec of record asserting the required posture.

*Rationale:* no un-archived artifact may assert the advisory posture or present the deleted workflow and v0.5.0 pins as current; the spec of record must match the shipped configuration.

## Risks / Trade-offs

- **Callee runtime bound.** A hung callee job blocks merge for up to the callee's internal timeout (GitHub default 360 minutes); unwedging is a re-push (per-ref cancel-in-progress). Filed as a follow-up issue from the PR #123 review.
- **Truth-table regression.** The `ci-ok` truth table has no in-repo test harness; the nine-row verification is one-time review evidence. Filed as a follow-up issue from the PR #123 review.
- **Unattended pin bumps.** Dependabot advances the `uses:` SHA and its `# vX.Y.Z` comment but never `with: version:`; the coherence check turns that drift into a red required check rather than a silent skew, and a person moves both pins together.
- **External chain unchanged.** The workflow SHA → release binary → ripwire build → toolchain chain is unchanged by the posture flip; a failure anywhere in it now blocks merge, which is the intended behavior.
