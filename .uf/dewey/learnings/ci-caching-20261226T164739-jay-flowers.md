---
tag: ci-caching
author: jay-flowers
category: pattern
created_at: 2026-12-26T16:47:39Z
identity: ci-caching-20261226T164739-jay-flowers
tier: draft
as_of: "snake-eyes@018302429ddfaf4baf948ea2c9ce0c28f901f8ff"
---

A pull_request-only workflow can never seed the default-branch cache, so any source build it performs (e.g. a ~4.5-minute ripwire cmake/gcc build) is re-paid in full by every new PR, and cancel-in-progress can discard a build before its cache save. A scheduled or push-to-main seeding run is the amortization fix.
