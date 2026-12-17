## ADDED Requirements

### Requirement: the guard fails when the disallowed name appears in tracked file content or paths

The name guard workflow SHALL scan the checked-out repository tree for the disallowed name, matched case-insensitively by the extended regular expression `gh[-_[:space:]]*hud` (the tool's two halves with any run of `-`, `_`, or whitespace between them, including none). It SHALL scan tracked file content (skipping binary files) and tracked file paths. The workflow run SHALL fail with an error message naming the surface when any match is found, and SHALL pass both checks when nothing matches.

#### Scenario: tracked file containing the name

- **WHEN** a tracked file's content matches the pattern
- **THEN** the name-guard job fails and the error message lists the match locations

#### Scenario: tracked file named with the name

- **WHEN** a tracked file's path matches the pattern
- **THEN** the name-guard job fails and the error message lists the matching paths

#### Scenario: repeated separators

- **WHEN** a tracked file contains the two halves separated by more than one separator character (for example `--` or two spaces)
- **THEN** the name-guard job fails

#### Scenario: clean tree

- **WHEN** no tracked file content or path matches the pattern
- **THEN** the file checks pass without failing the run

### Requirement: the guard fails when the disallowed name appears in a pull request's title or body

The name guard workflow SHALL scan the pull request title and body (exposed to the check as `PR_TITLE` and `PR_BODY`) for the same pattern. The workflow run SHALL fail with an error message when any match is found, regardless of the body's length. On `push` events, where no pull request context exists, the check SHALL pass because both variables are empty.

#### Scenario: pull request text containing the name

- **WHEN** a pull request event fires and the title or body matches the pattern
- **THEN** the name-guard job fails and the error message names the pull request title or body

#### Scenario: long pull request body

- **WHEN** the body is larger than the pipe buffer (64 KiB) and the name appears after that point
- **THEN** the name-guard job still fails; the match never reads as a pass

#### Scenario: push event

- **WHEN** the workflow runs on a `push` event to `main`
- **THEN** the file checks still scan the tree and the PR-text check passes on empty input

### Requirement: the guard fails closed on search errors

Each check SHALL treat its search command's exit status as three outcomes: `0` is a match (fail), `1` is clean (pass), and any other status is a search error. A search error SHALL fail the run with an error message naming the surface and the exit status, never read as "no match".

#### Scenario: the file search errors

- **WHEN** `git grep` exits with status 2 or higher (for example, the repository can't be read)
- **THEN** the name-guard job fails and reports the search error

### Requirement: the pattern's stored form is self-excluding

The pattern SHALL be stored in the workflow file as the shell concatenation of two literals, `'gh[-_[:space:]]*h'` and `'ud'`. The stored form SHALL NOT match the effective regex: the `[` that follows `gh` in the literal is neither the letter `h` nor a member of the separator class, so the workflow file, and any documentation quoting the stored form or the effective regex, never contains a string the guard flags.

#### Scenario: the guard does not flag its own definition

- **WHEN** the name-guard workflow runs against a repository that contains its own pattern definition
- **THEN** the file checks pass

### Requirement: the guard runs on pull request activity and main pushes, without cancelling verdicts

The workflow SHALL trigger on `pull_request` events of type `opened`, `edited`, `synchronize`, and `reopened`, and on `push` events targeting `main`. It SHALL declare a concurrency group per workflow and ref with `cancel-in-progress: false`, so runs for one ref queue rather than stack, and an in-flight run's verdict is never erased by cancellation.

#### Scenario: pull request edit rescans the text

- **WHEN** a pull request's title or body is edited after opening
- **THEN** the name guard runs again and scans the updated text

#### Scenario: a second event arrives while a run is in progress

- **WHEN** a new event for the same ref fires while a name-guard run is in progress
- **THEN** the in-progress run completes and reports its verdict

### Requirement: the guard is signal-only

The name guard workflow SHALL operate as a non-required check: a red name-guard run does not by itself block a merge. The workflow header SHALL state this posture. Wiring the guard into the required-checks ruleset or CI aggregation is a separately tracked decision.

#### Scenario: automation merges on required-check green

- **WHEN** automation merges a pull request whose required checks are green but whose name-guard run is red
- **THEN** the merge proceeds; the red run signals without blocking

### Requirement: accepted gaps are documented and deliberate

The guard SHALL NOT scan binary file content, issues, comments, releases, or branch names, and SHALL NOT scan a feature-branch push until a pull request opens. The workflow header and the design document SHALL record these gaps.

#### Scenario: a binary file containing the name

- **WHEN** a tracked binary file contains the name
- **THEN** the guard passes; binary content is an accepted, documented gap
