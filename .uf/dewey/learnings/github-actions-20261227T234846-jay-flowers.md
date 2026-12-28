---
tag: github-actions
author: jay-flowers
category: gotcha
created_at: 2026-12-27T23:48:46Z
identity: github-actions-20261227T234846-jay-flowers
tier: draft
as_of: "snake-eyes@58d28e418229b29c10beaed7182ed2b27a975772"
---

A job that invokes a reusable workflow via `uses:` cannot declare `timeout-minutes` in the caller, so any runtime bound for it must be enforced inside the callee or via cancel-in-progress — a hung callee otherwise blocks merge for up to GitHub's 360-minute default. When such a job moves from a standalone workflow into a multi-event workflow, it inherits only the surviving workflow-level concurrency: verify the cancel-in-progress expression still evaluates true for the moved job's event refs (`github.ref != 'refs/heads/main'` is true for `refs/pull/*`, so a re-push unwedges a hung run).
