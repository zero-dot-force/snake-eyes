---
tag: governance
author: jay-flowers
category: gotcha
created_at: 2026-12-17T15:36:15Z
identity: governance-20261217T153615-jay-flowers
tier: draft
as_of: "snake-eyes@8ca7c0a6e9f43560513108b200f89b6418d58482"
evidence:
  - "session:ses_d7b61b407ffeYG7znxAL4kiuHk"
  - "zero-dot-force/snake-eyes#64"
---

When a repo's constitution enumerates a closed list of spec-exempt change types, a tooling-sanctioned "quick/chore" tier does not extend that list — new executable CI configuration is behavior-altering and needs spec artifacts even when the rest of the PR is exempt comment-only work.
