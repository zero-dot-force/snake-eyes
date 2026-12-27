## ADDED Requirements

### Requirement: Structural gate invocation

The repository SHALL run a vibe-check structural-gate workflow on pull requests targeting `main`, invoking the reusable gate pinned by commit SHA — a merge including zero-dot-force/vibe-check#211 (Python support) — with the release binary pinned via `with: version:`. The workflow SHALL grant `permissions: contents: read` only, and its concurrency group SHALL cancel in-progress runs for the same ref.

#### Scenario: Pull request to main

- **WHEN** a pull request targeting `main` is opened or updated
- **THEN** the structural gate runs, writes its analysis to the run's job summary, and concludes without failing the pull request

### Requirement: Pin pair advances together

The gate's two pins — the `uses:` workflow SHA and the `with: version:` release tag — SHALL move together to the first vibe-check release that includes #211 (tracked in #86). Until they move, dependabot SHALL keep vibe-check bumps out of its grouped actions updates, and auto-merge SHALL skip standalone vibe-check bumps so the pair never advances alone.

#### Scenario: Pin pair advances together

- **WHEN** a vibe-check release including #211 ships and the `uses:` SHA is bumped
- **THEN** the bump stays out of dependabot's grouped actions updates and out of auto-merge, so the `uses:` and `version:` pins advance together by a person, per #86

### Requirement: The gate never fails a pull request

The gate SHALL be advisory: for Python the ripwire graph is always partial and `diff --gate` SHALL downgrade a partial result to COMMENT, so structural findings arrive in the run's job summary (the gate has `contents: read` only and posts no PR comment). The check SHALL NOT fail a pull request, and a red icon SHALL mean a workflow/infrastructure failure (pin mismatch, missing toolchain, timeout), never a structural verdict. The gate SHALL NOT be a required check. The partial-to-COMMENT downgrade this requirement relies on is callee-owned and callee-tested at the pinned release: in `cmd/vibe-check/diff_test.go` at the pinned workflow commit `47eea611` (and at the `v0.5.0` binary's tag), `TestRunDiff_JSONScenarios` case `partial_build_unreliable` expects a partial build with a load-error warning to yield verdict COMMENT, `TestRunDiff_PartialBuildSuppressesAddedRemoved` expects `metrics.VerdictComment`, and `TestRunDiff_PartialBuildTableAnnotation` expects the rendered table to carry `partial build`, `measurement unreliable`, and `Verdict: COMMENT`. Reading a red icon as toolchain drift cites these fixtures as the verification evidence; when the pin pair moves (tracked in #86), the fixtures are re-checked at the new release.

#### Scenario: Python partial result

- **WHEN** the gate analyzes this Python repository and the ripwire graph is partial
- **THEN** `diff --gate` downgrades the result to COMMENT and the analysis is written to the run's job summary

#### Scenario: Red check icon

- **WHEN** the check displays a red icon
- **THEN** it signals a workflow/infrastructure failure (pin mismatch, missing toolchain, timeout), never a structural verdict, and the analysis is read from the run's job summary

### Requirement: Vibe-check tooling matches the repository

The scaffolded vibe-check tooling (`/vibe-check` and its agents) SHALL describe this Python repository. Module paths SHALL resolve from `pyproject.toml` (directory name as fallback); gate thresholds SHALL be stated in the agent prompt; install guidance SHALL point at the pinned release binary; `go/packages`/cgo claims SHALL be scoped to Go language mode.

The v0.7.0 regeneration (`vibe-check init --force` from the pinned v0.7.0 binary; PR #121) is recorded here as a deliberate acceptance with one deviation. Accepted as deliberate template content: language-generic wording naming "Go, Python or TypeScript", and citations of vibe-check's own source files (for example `metrics/verdict.go`) where the file states their provenance (a note naming the vibe-check repository). Example paths SHALL still reference paths that exist in this repository — `./src/snake_eyes`, never `./internal`. Recorded binary change: the v0.7.0 binary treats an unresolvable (empty) module path as a hard stop rather than warning and proceeding. Deviation: the `rm -rf /tmp/vibe-entropy.??????????` workspace-cleanup allowlist entry shipped by the template is dropped from divisor-entropy — its documented ten-`?` bound is arithmetically false under whole-value matcher semantics (`?` does not exclude `/`, and `/../../etc` is exactly ten characters) — so divisor-entropy removes the base worktree with `git worktree remove --force` and `git worktree prune` and leaves the `0700` `mktemp` workspace, holding only inert JSON, to the OS temp reaper; the template-side fix is tracked upstream in zero-dot-force/vibe-check.

#### Scenario: Module-path resolution

- **WHEN** an agent needs the module path for snapshot storage or retrieval
- **THEN** it reads the project name from `pyproject.toml`, falling back to the directory name with a warning

#### Scenario: Regenerated template content

- **WHEN** the tooling is regenerated from a pinned release (`vibe-check init --force`)
- **THEN** language-generic descriptions and provenance-stated citations of vibe-check's own source files are accepted as deliberate template content, example paths are restored to repository-matched paths such as `./src/snake_eyes`, and every local deviation from the template output is recorded in this delta

#### Scenario: Workspace cleanup deviation

- **WHEN** divisor-entropy completes a run — success, degraded, or failure
- **THEN** it removes the base worktree with `git worktree remove --force`, runs `git worktree prune`, runs no `rm` command (no `rm` entry exists in its allowlist), and leaves the `0700` `mktemp` workspace to the OS temp reaper

### Requirement: Analyze invocations pass a directory

Every `vibe-check analyze` invocation in the tooling SHALL pass a directory path such as `.`, never a package pattern such as `./...`, which fails path validation with exit code 2.

#### Scenario: Package pattern rejected

- **WHEN** a `vibe-check analyze` invocation is composed
- **THEN** it passes a directory path such as `.`; patterns such as `./...` fail path validation with exit code 2 and are never used
