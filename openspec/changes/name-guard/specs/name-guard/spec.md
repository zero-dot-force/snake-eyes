## ADDED Requirements

### Requirement: the guard fails when the disallowed name appears in tracked file content

The name guard workflow SHALL scan the checked-out repository tree — tracked file content, skipping binary files — for the disallowed name, matched case-insensitively by the extended regular expression `gh[-_ ]?hud` (the tool's two halves with an optional single `-`, `_`, or space separator). The workflow run SHALL fail with an error message naming the offending files when any match is found, and SHALL pass the file check when no tracked content matches.

#### Scenario: tracked file containing the name

- **WHEN** a tracked file's content matches the pattern
- **THEN** the name-guard job fails and the error message lists the match locations

#### Scenario: clean tree

- **WHEN** no tracked file content matches the pattern
- **THEN** the file check passes without failing the run

### Requirement: the guard fails when the disallowed name appears in a pull request's title or body

The name guard workflow SHALL scan the pull request title and body (exposed to the check as `PR_TITLE` and `PR_BODY`) for the same pattern. The workflow run SHALL fail with an error message when any match is found. On `push` events, where no pull request context exists, the check SHALL no-op because both variables are empty.

#### Scenario: pull request text containing the name

- **WHEN** a pull request event fires and the title or body matches the pattern
- **THEN** the name-guard job fails and the error message names the pull request title or body

#### Scenario: push event

- **WHEN** the workflow runs on a `push` event to `main`
- **THEN** the file check still scans the tree and the PR-text check no-ops

### Requirement: the pattern's stored form is self-excluding

The pattern SHALL be stored in the workflow file as the shell concatenation of two literals, `'gh[-_ ]?h'` and `'ud'`. The stored form SHALL NOT match the effective regex: the character class bracket that follows `gh` in the literal can be matched by neither the literal `h` nor any member of the class `[-_ ]`, so the workflow file — and any documentation quoting the stored form — never contains a string the guard flags.

#### Scenario: the guard does not flag its own definition

- **WHEN** the name-guard workflow runs against a repository that contains its own pattern definition
- **THEN** the file check passes; the stored pattern form does not match the effective regex

### Requirement: the guard runs on pull request activity and main pushes

The workflow SHALL trigger on `pull_request` events of type `opened`, `edited`, `synchronize`, and `reopened`, and on `push` events targeting `main`, so every change to a pull request's text, its head tree, or to `main` itself is scanned.

#### Scenario: pull request edit rescans the text

- **WHEN** a pull request's title or body is edited after opening
- **THEN** the name guard runs again and scans the updated text

### Requirement: the guard is signal-only

The name guard workflow SHALL operate as a non-required check: a red name-guard run does not by itself block a merge. This posture is deliberate and documented in the pull request that introduced the guard; wiring the guard into the required-checks ruleset or CI aggregation is a separately tracked decision.

#### Scenario: automation merges on required-check green

- **WHEN** automation merges a pull request whose required checks are green but whose name-guard run is red
- **THEN** the merge proceeds; the red run signals without blocking (tracked follow-up decision)

### Requirement: accepted gaps are documented and deliberate

The guard's scope SHALL be content-only (file names are not scanned; binary file content is skipped) and trigger-bounded (issues, review comments, releases, and branch names are not checked; a feature-branch push is not scanned until a pull request opens). These gaps are accepted and recorded in the change's design document rather than silently assumed.

#### Scenario: a file whose name matches but whose content does not

- **WHEN** a tracked file is named with the disallowed name but its content does not match the pattern
- **THEN** the guard passes; the file-name surface is an accepted, documented gap
