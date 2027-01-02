---
tag: vendored-code
author: jay-flowers
category: context
created_at: 2027-01-02T21:18:35Z
identity: vendored-code-20270102T211835-jay-flowers
tier: draft
as_of: "zero-dot-force/snake-eyes@4bf8e548150275e481cdd334a11b25c0bb7de6fd"
evidence:
  - ".opencode/lib/"
---

.opencode/lib/ in snake-eyes (20 TypeScript files, ~14k lines at uf 0.33.0) is uf-managed vendored runtime, not hand-written project code. The four tracked plugins (invoke-agent, review-dispatch, uf-finale, uf-workflow) import it at load time, and uf re-scaffold PRs regenerate the folder wholesale (PR #154 tracked the 0.33.0 set; the announced PR #153 re-scaffolds with 0.34.0). Hand-edits to these files are overwritten by the next re-scaffold; reviews should verify provenance (upstream references, no repo-specific modifications), secrets cleanliness, and that the committed set exactly matches the plugins' import graph rather than applying line-level project style expectations.
