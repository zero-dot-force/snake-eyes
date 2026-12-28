---
tag: dewey-distill
author: jay-flowers
category: gotcha
created_at: 2026-12-28T00:14:05Z
identity: dewey-distill-20261228T001405-jay-flowers
tier: draft
as_of: "snake-eyes@f820f39b4ac9ef851e503cbce2db62c2b6dabad8"
evidence:
  - "dewey:.uf/dewey/config.yaml"
  - "dewey:.github/workflows/dewey-distill.yml"
---

The weekly distill run's scope is only as fresh as the vault clone's default-branch ref. /dewey-distill-auto resolves the ref through the gitref fallback chain (vault config → global config → DEWEY_DEFAULT_BRANCH_REF → git config dewey.defaultBranchRef → origin/main), and this vault's .uf/dewey/config.yaml sets no gitref, so scope lands on origin/main — the jflowers/snake-eyes fork's remote-tracking ref. The scope step does not fetch, so learnings pushed after the clone's last fetch, or still unpushed in the local tree, are excluded from that run's scope by design and carry forward to a future run. The 2026-12-28 run (run_id 20261228T000311-44586b07) scoped from origin/main@ae8ed212 (a Dec 6 commit) while newer learnings already sat on the fork's main; it correctly distilled only the 9 learnings visible at the ref. A post-run `git fetch origin` refreshed the tracking ref, so the next weekly run picks up the rest. Run `git fetch origin` (or push pending learning-store commits) when recent learnings must be covered by the next run.
