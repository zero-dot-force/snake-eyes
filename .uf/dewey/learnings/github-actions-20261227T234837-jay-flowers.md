---
tag: github-actions
author: jay-flowers
category: gotcha
created_at: 2026-12-27T23:48:37Z
identity: github-actions-20261227T234837-jay-flowers
tier: draft
as_of: "snake-eyes@58d28e418229b29c10beaed7182ed2b27a975772"
---

Moving a standalone gate workflow into a multi-event workflow like ci.yml silently transfers its invocation guarantees to workflow-level keys: the branch filter (`on.pull_request.branches: [main]`) and the concurrency group (`ci-<ref>`, cancel-in-progress) now carry what the deleted workflow's own `on:`/`concurrency:` blocks carried. Spec-of-record invocation claims ("targeting main", "per-ref cancel-in-progress") remain true only via that unrelated workflow-level config, so anchor the claims to it or they break silently if someone later widens the trigger.
