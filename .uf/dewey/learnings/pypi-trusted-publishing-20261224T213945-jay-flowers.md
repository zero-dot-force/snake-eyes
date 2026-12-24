---
tag: pypi-trusted-publishing
author: jay-flowers
category: reference
created_at: 2026-12-24T21:39:45Z
identity: pypi-trusted-publishing-20261224T213945-jay-flowers
tier: draft
as_of: "zero-dot-force/snake-eyes@492e78d361977bca01a71b69a0663c8c292b22c2"
evidence:
  - "pr:zero-dot-force/snake-eyes#76"
  - ".github/workflows/release.yml"
---

PyPI trusted publishing binds repository + workflow filename + environment name — not workflow-file content. Cosmetic edits to a publish workflow (run-name, new optional inputs) do not alter the OIDC subject PyPI verifies and require no publisher re-registration; moving the publish step to another file or environment does.
