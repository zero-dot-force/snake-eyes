---
tag: injection-safety
author: jay-flowers
category: reference
created_at: 2026-12-26T16:47:36Z
identity: injection-safety-20261226T164736-jay-flowers
tier: draft
as_of: "snake-eyes@018302429ddfaf4baf948ea2c9ce0c28f901f8ff"
---

The ordered ref-validation pipeline regex ^[A-Za-z0-9._/-]+$ → git check-ref-format → git rev-parse --verify --end-of-options closes shell-metacharacter injection and valued-option injection (= and space are rejected by the regex), but only the bash allowlist is mechanically enforced — the regex and its ordering are prompt-enforced and must be worded unambiguously in agent instructions (state the full ordered validation, not just the regex, as the git fetch precondition).
