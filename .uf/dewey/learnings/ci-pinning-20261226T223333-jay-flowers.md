---
tag: ci-pinning
author: jay-flowers
category: pattern
created_at: 2026-12-26T22:33:33Z
identity: ci-pinning-20261226T223333-jay-flowers
tier: draft
as_of: "snake-eyes@dec6f55edc2780c15bd0c5385a9d22500e828db8"
---

To enforce move-together pins on a reusable workflow, exclude the dependency from dependabot groups (forcing standalone PRs whose branch slug always retains the repo name) and back it with an automerge if-guard on (author, branch substring) — grouped titles are generic, so the exclusion, not the guard, is the load-bearing layer.
