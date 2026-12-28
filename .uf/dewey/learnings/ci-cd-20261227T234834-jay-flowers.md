---
tag: ci-cd
author: jay-flowers
category: pattern
created_at: 2026-12-27T23:48:34Z
identity: ci-cd-20261227T234834-jay-flowers
tier: draft
as_of: "snake-eyes@58d28e418229b29c10beaed7182ed2b27a975772"
---

Enforcing a reusable-workflow pin pair (`uses:` SHA with its `# vX.Y.Z` comment vs `with: version:`) inside the always-run required check strictly dominates dependabot group exclusions and author/title-based automerge guards, which are bypassable and cover only unattended bumps. Dependabot advances `uses:` and its comment together but never a `with: version:` input, so the coherence assert that compares them on every event (including chore-classified bump PRs where test and gate jobs are skipped) is the only non-bypassable enforcement. Build it fail-closed: read the workflow from the PR's own checkout (persist-credentials: false), require exactly one match per pin, hard-error otherwise. Known limits: it proves comment↔input equality, not that the SHA dereferences to the tag (tag-deref hardening is separate), and the version extraction must be scoped to the owning job's `with:` block, not global indentation.
