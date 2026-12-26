---
tag: agent-conventions
author: jay-flowers
category: pattern
created_at: 2026-12-26T22:33:30Z
identity: agent-conventions-20261226T223330-jay-flowers
tier: draft
as_of: "snake-eyes@dec6f55edc2780c15bd0c5385a9d22500e828db8"
---

When two agent prompt files must implement the same protocol (storage format, dedup key), make each name the other and quote the exact field paths — cross-anchoring is the prompt-file substitute for a shared module.
