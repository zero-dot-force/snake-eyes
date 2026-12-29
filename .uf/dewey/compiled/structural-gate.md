---
topic: structural-gate
tier: draft
compiled_at: 2026-12-29T13:35:04Z
compiled_by: dewey-distill-auto
synthesis_model: gpt-6.2-sol
sources:
  - structural-gate-20261226T223332-jay-flowers
  - structural-gate-20261227T220807-jay-flowers
  - structural-gate-20261227T230026-jay-flowers
---

# structural-gate

## Interpreting Python diff results

For Python repositories, ripwire graphs always have `partial` status, so vibe-check diff always downgrades the result to `COMMENT`; a Python PR cannot earn `APPROVE` from the diff. [structural-gate-20261226T223332-jay-flowers]

Use the zero-delta table together with stable entropy as the meaningful signal for a Python PR. [structural-gate-20261226T223332-jay-flowers]

## Keeping governance aligned with CI changes

When a PR deletes a workflow file or changes a CI gate’s merge posture, search for the governance record as well as code references. [structural-gate-20261227T220807-jay-flowers]

An unarchived OpenSpec change that documented the old posture can still require the gate to be advisory or state that it “SHALL NOT be a required check.” [structural-gate-20261227T220807-jay-flowers]

If the new posture contradicts those requirements, update or supersede the governance record in the same PR. [structural-gate-20261227T220807-jay-flowers]

## Preserving verification commitments when moving a pin

If a spec change removes or archives a requirement with a pin-bound verification commitment, the PR that moves the pin must fulfill the commitment in an active verification surface, such as a fixture re-check or an equivalent behavioral check, or explicitly record the deferral and link to its tracker. [structural-gate-20261227T230026-jay-flowers]

Otherwise, the spec of record makes an empirical claim whose supporting evidence disappeared with the requirement. [structural-gate-20261227T230026-jay-flowers]
