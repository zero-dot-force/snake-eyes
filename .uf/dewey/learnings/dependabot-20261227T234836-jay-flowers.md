---
tag: dependabot
author: jay-flowers
category: gotcha
created_at: 2026-12-27T23:48:36Z
identity: dependabot-20261227T234836-jay-flowers
tier: draft
as_of: "snake-eyes@58d28e418229b29c10beaed7182ed2b27a975772"
---

A dependabot `exclude-patterns` entry for a two-pin reusable-workflow dependency serves two functions: enforcement (keeping its bumps out of automerge) and isolation (keeping its half-bump — `uses:` SHA + version comment, never the `with: version:` input — out of the catch-all group). Replacing only enforcement with a required-set coherence check silently drops isolation: at the next upstream release the red pin-bump PR lands inside the generic `actions` group and blocks every unrelated action bump sharing it (including security patches), and dependabot regenerates the red group each cycle until a person moves `with: version:`. Either keep a dedicated group for the paired-pin dependency or explicitly document the coupling — the recurring red group PR is the designed pin-alignment signal, not a CI outage.
