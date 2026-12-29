---
topic: governance
tier: draft
compiled_at: 2026-12-29T13:34:37Z
compiled_by: dewey-distill-auto
synthesis_model: gpt-6.2-sol
sources:
  - governance-20261201T023249-jay-flowers
  - governance-20261217T153615-jay-flowers
  - governance-20261224T213949-jay-flowers
  - governance-20261224T221130-jay-flowers
  - governance-20261226T164738-jay-flowers
  - governance-20261227T220805-jay-flowers
---

# governance

## Spec-First applies to configuration

The Snake Eyes constitution’s Spec-First Development MUST (constitution.md:185) applies to configuration as well as source code, including CI workflows and `.uf` governance configuration. [governance-20261226T164738-jay-flowers] Behavior-altering changes to `.github/workflows/*` require an OpenSpec proposal, design, and tasks before implementation; use `openspec/changes/name-guard` as the template for workflow-only changes. [governance-20261224T213949-jay-flowers, governance-20261227T220805-jay-flowers]

The constitution’s exemption list is closed: constitution amendments, typo or comment-only fixes that do not alter behavior, and emergency hotfixes. [governance-20261224T213949-jay-flowers] A tooling-sanctioned “quick/chore” tier does not expand that list: adding executable CI configuration requires spec artifacts even if the rest of the PR is exempt comment-only work. [governance-20261217T153615-jay-flowers]

## Authorization and merge review

The documented Dependabot automerge policy is standing authorization for first-party organization pin updates in their own Dependabot group: patch and minor bumps may self-merge once required checks pass, without a spec artifact or per-bump manual verification. [governance-20261201T023249-jay-flowers]

A human-approved issue that reverses SHALLs in an OpenSpec change authorizes the new behavior, not a waiver of Spec-First: the proposal, design, and tasks still need to precede the configuration change. [governance-20261227T220805-jay-flowers] Leaving an unarchived spec of record that contradicts the current implementation compounds the violation. [governance-20261227T220805-jay-flowers]

`AGENTS.md` classifies constitution violations as CRITICAL, so an undocumented configuration PR blocks merge unless there is a recorded human exemption or, at minimum, a retroactive OpenSpec proposal, design, and tasks. [governance-20261226T164738-jay-flowers] Apply that standard consistently: the council should flag the same omission as CRITICAL, as it did for the prior CI-gate PR. [governance-20261227T220805-jay-flowers]

## Remediating a missed spec

If the spec was not written first, record the change before merge if possible. [governance-20261224T213949-jay-flowers] A backfill remediates the violation only if it explicitly acknowledges that implementation preceded the spec and documents exactly what shipped, including defects, trust boundaries, and deferred follow-ups. [governance-20261224T221130-jay-flowers] Mark tasks as “recorded here retroactively” and describe known defects in the design—for example, a trailing space in the run-name template when an input is omitted—instead of substituting the PR’s intended behavior or hiding the order of events. [governance-20261224T221130-jay-flowers]
