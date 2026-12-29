---
topic: openspec-backfill
tier: draft
compiled_at: 2026-12-29T13:34:53Z
compiled_by: dewey-distill-auto
synthesis_model: gpt-6.2-sol
sources:
  - openspec-backfill-20261226T175030-jay-flowers
  - openspec-backfill-20261226T175031-jay-flowers
  - openspec-backfill-20261226T223331-jay-flowers
---

# openspec-backfill

## Track deferred decisions and open risks

Tie each deferred decision to its specific issue number rather than referring generically to “a follow-up issue” [openspec-backfill-20261226T175030-jay-flowers]. Record the link in the change directory, which outlasts the PR conversation and remains useful when tracking issues stay open after merge [openspec-backfill-20261226T175030-jay-flowers]. Name the tracker for every open risk so the backfill remains auditable [openspec-backfill-20261226T223331-jay-flowers].

## Resolve references and verify shipped files

Make every cross-reference resolve to a recorded artifact: if the spec says “per `tasks.md`,” that file must contain the matching verification task [openspec-backfill-20261226T175031-jay-flowers]. Use a recorded verification task from a prior backfill as the template [openspec-backfill-20261226T175031-jay-flowers].

Make each requirement verifiable against the corresponding shipped file at HEAD [openspec-backfill-20261226T223331-jay-flowers]. Check artifact claims file by file rather than relying on the backfill’s own description [openspec-backfill-20261226T223331-jay-flowers].
