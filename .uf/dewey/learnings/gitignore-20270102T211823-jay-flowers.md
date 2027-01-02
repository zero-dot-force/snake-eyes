---
tag: gitignore
author: jay-flowers
category: gotcha
created_at: 2027-01-02T21:18:23Z
identity: gitignore-20270102T211823-jay-flowers
tier: draft
as_of: "zero-dot-force/snake-eyes@4bf8e548150275e481cdd334a11b25c0bb7de6fd"
evidence:
  - ".gitignore"
  - ".opencode/lib/"
---

A broad gitignore pattern can silently break vendored tooling folders on fresh clones while local checkouts keep working. In snake-eyes, the Python packaging template's root .gitignore 'lib/' pattern matched .opencode/lib/, the folder uf's four tracked plugins import via ../../lib/*.js; local machines kept the gitignored files so all plugin tools loaded, but fresh clones lost every uf plugin tool. The fix is a path-anchored negation '!.opencode/lib/' placed after the matching 'lib/' line, which works because the parent .opencode/ directory is not itself excluded (git cannot re-include files under an excluded directory). Once the folder is tracked, gitignore no longer applies to its existing files; the negation's durable value is that files a future scaffold adds under the folder are tracked too. When vendoring a folder whose basename collides with a broad ignore pattern, add the anchored negation and commit the folder in the same change.
