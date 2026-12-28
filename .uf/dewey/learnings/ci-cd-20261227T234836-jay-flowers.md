---
tag: ci-cd
author: jay-flowers
category: pattern
created_at: 2026-12-27T23:48:36Z
identity: ci-cd-20261227T234836-jay-flowers
tier: draft
as_of: "snake-eyes@58d28e418229b29c10beaed7182ed2b27a975772"
---

A `uses:` gate job's `if:` expression and the always-run required-check aggregator's expectation branch are one invariant written in two languages (`github.event_name == 'pull_request' && needs.scope.outputs.code == 'true'` vs `[ "$EVENT" = pull_request ] && [ "$CODE" = true ]`); any edit to one without the other creates a workflow state the truth table cannot explain. The pair must change together, and the row-by-row truth-table verification must re-run on every edit to either half.
