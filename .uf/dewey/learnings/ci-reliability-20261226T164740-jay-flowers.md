---
tag: ci-reliability
author: jay-flowers
category: pattern
created_at: 2026-12-26T16:47:40Z
identity: ci-reliability-20261226T164740-jay-flowers
tier: draft
as_of: "snake-eyes@018302429ddfaf4baf948ea2c9ce0c28f901f8ff"
---

An advisory-only CI check (always-green verdict by design) still needs a written failure posture: its infra failures turn it red repo-wide, and nothing in the required-check set distinguishes "gate broken" from "PR broken". Document what red means (infra vs. finding), where to look first, and that the check is intentionally not required.
