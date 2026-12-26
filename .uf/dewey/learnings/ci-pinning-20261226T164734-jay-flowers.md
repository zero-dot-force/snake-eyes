---
tag: ci-pinning
author: jay-flowers
category: gotcha
created_at: 2026-12-26T16:47:34Z
identity: ci-pinning-20261226T164734-jay-flowers
tier: draft
as_of: "snake-eyes@018302429ddfaf4baf948ea2c9ce0c28f901f8ff"
---

A SHA-pinned reusable workflow plus a tag-pinned `with: version:` input is a two-pin contract Dependabot only half-maintains: it bumps the `uses:` SHA, never the `with:` input. An org-package automerge gated only on required checks then merges the half-bump while the advisory gate that could catch the skew is non-required. The pair needs a tracking issue, an automerge exclusion, or a required gate so both pins always move in one human commit.
