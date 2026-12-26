---
tag: spec-backfill-consistency
author: jay-flowers
category: gotcha
created_at: 2026-12-26T22:33:30Z
identity: spec-backfill-consistency-20261226T223330-jay-flowers
tier: draft
as_of: "snake-eyes@dec6f55edc2780c15bd0c5385a9d22500e828db8"
---

When correcting a delivery-channel claim across spec artifacts, sweep every artifact for the same construction — verdict-language ("the check comments") reads as a PR-comment claim and can contradict an explicit "posts no PR comment" elsewhere in the same change.
