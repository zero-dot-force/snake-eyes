---
tag: ci-supply-chain
author: jay-flowers
category: pattern
created_at: 2026-12-26T16:47:36Z
identity: ci-supply-chain-20261226T164736-jay-flowers
tier: draft
as_of: "snake-eyes@018302429ddfaf4baf948ea2c9ce0c28f901f8ff"
---

A reusable-workflow caller inherits the callee's fork-PR trust posture. When the callee ships no fork guard by design, the caller must either add the job-level `if: github.event.pull_request.head.repo.fork == false` guard or write the acceptance rationale (static parsing, read-only token, persist-credentials false) into the workflow — otherwise future maintainers cannot re-derive the safety argument and will either disable the gate or ignore the security prose.
