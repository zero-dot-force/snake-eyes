---
tag: ci-pinning
author: jay-flowers
category: gotcha
created_at: 2026-12-30T15:10:16Z
identity: ci-pinning-20261230T151016-jay-flowers
tier: draft
as_of: "snake-eyes@c033ebf36a10ef408a44d46ee8854764daf0c3e0"
---

Dependabot bump-PR bodies quote upstream commit-log subjects verbatim, so a repo text guard that scans PR title/body can fail on metadata the diff never touches. The resolution that preserves head SHA, CI evidence, and the auto-merge path is editing the PR body, with the guard's green re-run on the unchanged head as closure evidence.
