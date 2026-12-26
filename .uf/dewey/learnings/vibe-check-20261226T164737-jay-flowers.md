---
tag: vibe-check
author: jay-flowers
category: gotcha
created_at: 2026-12-26T16:47:37Z
identity: vibe-check-20261226T164737-jay-flowers
tier: draft
as_of: "snake-eyes@018302429ddfaf4baf948ea2c9ce0c28f901f8ff"
---

The vibe-check scaffolded set is internally inconsistent about the analyze CLI contract: mx-f-architecture-trend.md hardcodes `./...` args that commands/vibe-check.md and vibe-check-reporter.md document as rejected with exit code 2 (analyze validates a directory, never a package pattern). The safe invocation is the directory `.`; one side of the contradiction must be corrected before the trending/snapshot path works.
