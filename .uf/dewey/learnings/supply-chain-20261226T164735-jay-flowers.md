---
tag: supply-chain
author: jay-flowers
category: gotcha
created_at: 2026-12-26T16:47:35Z
identity: supply-chain-20261226T164735-jay-flowers
tier: draft
as_of: "snake-eyes@018302429ddfaf4baf948ea2c9ce0c28f901f8ff"
---

Checksum-verifying a downloaded binary against checksums.txt from the same release is name-addressed verification: whoever can swap the artifact can swap the checksum. A SHA-pinned `uses:` does not cover a `version:` release-tag input; content-addressed pinning (a digest committed at the consumer's pinned ref) is required for the verification step to be load-bearing.
