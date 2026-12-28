---
tag: test-quality
author: jay-flowers
category: context
created_at: 2026-12-27T23:48:45Z
identity: test-quality-20261227T234845-jay-flowers
tier: draft
as_of: "snake-eyes@58d28e418229b29c10beaed7182ed2b27a975772"
---

For Python, a green vibe-check structural gate (through v0.7.0) proves the external chain ran — pinned workflow SHA, checksum-verified release binary, ripwire built from its tag on the runner, toolchain — not that structure was enforced: ripwire graphs are always partial and `diff --gate` downgrades partial results to COMMENT, so coupling/cohesion/cycle verdicts land only in the run's job summary and can never redden the check. Mis-stamped ripwire Linux release binaries force a runner source build, adding a network/toolchain leg to what "green" certifies.
