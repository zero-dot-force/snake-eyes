---
tag: github-actions
author: jay-flowers
category: pattern
created_at: 2026-12-17T15:36:16Z
identity: github-actions-20261217T153616-jay-flowers
tier: draft
as_of: "snake-eyes@8ca7c0a6e9f43560513108b200f89b6418d58482"
evidence:
  - "session:ses_d7b61b407ffeYG7znxAL4kiuHk"
  - "zero-dot-force/snake-eyes#64"
---

A name-forbidding grep guard must not match its own pattern; splitting the literal in the shell (e.g. `pattern='gh[-_ ]?h''ud'`) keeps the guard file itself clean while the assembled regex still catches every separator variant case-insensitively.
