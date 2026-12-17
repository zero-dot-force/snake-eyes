---
tag: github-actions
author: jay-flowers
category: gotcha
created_at: 2026-12-17T15:36:13Z
identity: github-actions-20261217T153613-jay-flowers
tier: draft
as_of: "snake-eyes@8ca7c0a6e9f43560513108b200f89b6418d58482"
evidence:
  - "session:ses_d7b6252c9ffeiT3X0PtxYaDCsW"
  - "zero-dot-force/snake-eyes#64"
---

A `set -o pipefail` pipeline ending in `grep -q` inverts its own verdict: `grep -q` exits at the first match, the upstream writer takes SIGPIPE (exit 141), and pipefail reports 141 so the `if` sees "no match" — pass untrusted or variable-size input through a full-read `grep >/dev/null` or a here-string instead.
