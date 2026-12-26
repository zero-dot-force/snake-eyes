---
tag: ci-permissions
author: jay-flowers
category: gotcha
created_at: 2026-12-26T17:50:29Z
identity: ci-permissions-20261226T175029-jay-flowers
tier: draft
as_of: "snake-eyes@85d6b052f075ceafc643d02ebc2ecaf9c31f691f"
evidence:
  - "session:ses_d4c958825ffeOcuq1uFrHbwYkH"
  - "session:ses_d4c94fa08ffe7Syq3Aqg3EfMQ5"
  - "session:ses_d4c8d8d28ffecrLuzoAePpQW38"
---

A CI check granted `contents: read` cannot post PR comments — a reusable workflow can never deliver more than its caller's token allows. A spec or header claiming the analysis arrives "as a PR comment" is unsatisfiable, invites a permission-widening "fix" against least privilege (CI-020), and hides the real channel: the job step summary. Cross-check every recorded observable against the permissions that would produce it.
