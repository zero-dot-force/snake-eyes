---
tag: agent-security
author: jay-flowers
category: pattern
created_at: 2026-12-26T17:50:26Z
identity: agent-security-20261226T175026-jay-flowers
tier: draft
as_of: "snake-eyes@85d6b052f075ceafc643d02ebc2ecaf9c31f691f"
evidence:
  - "session:ses_d4c95cd49ffeW5RANphzM05U8g"
---

A scaffolded agent prompt that emits tool output derived from analyzed source inherits the analyzer's untrusted-input obligation. Verbatim-emission contracts and knowledge-base persistence (Dewey snapshots) turn session-local injection into cross-session persistence unless the prompt carries an explicit data-not-instructions rule — the CLI layer's static parsing does not protect the session layer.
