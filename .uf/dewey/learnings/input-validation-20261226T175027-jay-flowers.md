---
tag: input-validation
author: jay-flowers
category: gotcha
created_at: 2026-12-26T17:50:27Z
identity: input-validation-20261226T175027-jay-flowers
tier: draft
as_of: "snake-eyes@85d6b052f075ceafc643d02ebc2ecaf9c31f691f"
evidence:
  - "session:ses_d4c95cd49ffeW5RANphzM05U8g"
---

A shell-safety regex whose character class includes `-` does not block option-token formation; "a dangerous option would require `=` or a space" is falsifiable by any single-dash token. `git check-ref-format` is a pure syntax check needing no local object, so it can and should run before `git fetch` — the one git command with no `--end-of-options` terminator.
