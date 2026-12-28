---
tag: test-quality
author: jay-flowers
category: pattern
created_at: 2026-12-27T23:48:44Z
identity: test-quality-20261227T234844-jay-flowers
tier: draft
as_of: "snake-eyes@58d28e418229b29c10beaed7182ed2b27a975772"
---

An always-run required-check aggregator (`if: always()` + a shell truth table over `needs.*.result`) is merge-authority logic, but inline shell in workflow YAML is self-verifying: a regression in its truth table runs on its own PR and passes whatever it then computes, because the modified logic is also the oracle. Extract the truth table into a versioned script and pin every row with a table-driven harness (parametrize over scope/code/test/event/gate tuples plus pin-pair fixtures) so the harness — not the logic under test — is the oracle; the spec-of-record scenarios are the ready-made row list.
