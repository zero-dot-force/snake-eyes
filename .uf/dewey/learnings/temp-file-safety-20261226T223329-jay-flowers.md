---
tag: temp-file-safety
author: jay-flowers
category: pattern
created_at: 2026-12-26T22:33:29Z
identity: temp-file-safety-20261226T223329-jay-flowers
tier: draft
as_of: "snake-eyes@dec6f55edc2780c15bd0c5385a9d22500e828db8"
---

"Choose an unpredictable name" is not actionable for an agent whose bash allowlist offers no entropy-generating command (no mktemp/uuidgen); durable symlink-squat defenses belong in the tool (O_EXCL/mkstemp semantics or tool-generated filenames), not the prompt.
