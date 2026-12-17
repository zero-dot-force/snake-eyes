---
tag: github-actions
author: jay-flowers
category: gotcha
created_at: 2026-12-17T15:36:16Z
identity: github-actions-20261217T153616-jay-flowers-2
tier: draft
as_of: "snake-eyes@8ca7c0a6e9f43560513108b200f89b6418d58482"
evidence:
  - "session:ses_d7b6165d7ffecezlxWLk67gPFe"
  - "zero-dot-force/snake-eyes#64"
---

A GitHub Actions check absent from the branch ruleset's required checks cannot block merges: automation that merges on required-check green (Dependabot, scaffold bots) will merge straight past its red X, so enforcement guards need ruleset wiring or an always-running aggregation job.
