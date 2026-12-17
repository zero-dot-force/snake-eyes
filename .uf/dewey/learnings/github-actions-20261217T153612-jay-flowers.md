---
tag: github-actions
author: jay-flowers
category: gotcha
created_at: 2026-12-17T15:36:12Z
identity: github-actions-20261217T153612-jay-flowers
tier: draft
as_of: "snake-eyes@8ca7c0a6e9f43560513108b200f89b6418d58482"
evidence:
  - "session:ses_d7b6252c9ffeiT3X0PtxYaDCsW"
  - "session:ses_d7b6206e4ffeCmsg3GqPsM4CZR"
  - "session:ses_d7b6165d7ffecezlxWLk67gPFe"
  - "zero-dot-force/snake-eyes#64"
---

In GitHub Actions bash steps, `if cmd; then` swallows every non-zero exit as a false condition (errexit never fires in condition position), so a policy guard built on `git grep`/`grep` must distinguish exit 1 (no match, clean) from exit ≥ 2 (tool error) or the guard fails open exactly when its check tool breaks.
