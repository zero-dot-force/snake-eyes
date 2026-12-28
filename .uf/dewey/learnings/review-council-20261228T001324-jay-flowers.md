---
tag: review-council
author: jay-flowers
category: decision
created_at: 2026-12-28T00:13:24Z
identity: review-council-20261228T001324-jay-flowers
tier: draft
as_of: "snake-eyes@f820f39b4ac9ef851e503cbce2db62c2b6dabad8"
evidence:
  - "zero-dot-force/snake-eyes#115"
  - ".github/workflows/name-guard.yml"
---

When a signal-only governance guard polices PR metadata in a repo whose dependabot PRs auto-merge once required checks and approving reviews pass, the approving review is the sole enforcement point — a council verdict is a load-bearing merge action. A council persona whose own domain assessment is clean still withholds merge-eligibility APPROVE while the guard is red: approving over a red guard merges the policy violation into the org's permanent record with nothing left to enforce it, and the automerge consumes the approval immediately. Strict order: body remedy verified green first, approving review second. Never approve-then-fix.
