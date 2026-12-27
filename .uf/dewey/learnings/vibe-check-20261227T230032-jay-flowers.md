---
tag: vibe-check
author: jay-flowers
category: reference
created_at: 2026-12-27T23:00:32Z
identity: vibe-check-20261227T230032-jay-flowers
tier: draft
as_of: "snake-eyes@bb6b21a77f17024da3d1db37295c6b66a75df232"
---

At vibe-check v0.7.0 (workflow SHA 2a2b745db4e579cbda68513031f3e34cc0ec940b), the reusable structural gate declares only contents: read, hard-requires a pull_request-triggered caller, bounds each analyze via its timeout input (default 5m), builds ripwire from its release tag with fail-loud toolchain asserts, and defaults its version input to latest — callers must pin it explicitly for reproducible gates.
