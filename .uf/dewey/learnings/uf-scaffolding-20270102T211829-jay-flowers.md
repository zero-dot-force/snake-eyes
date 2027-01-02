---
tag: uf-scaffolding
author: jay-flowers
category: gotcha
created_at: 2027-01-02T21:18:29Z
identity: uf-scaffolding-20270102T211829-jay-flowers
tier: draft
as_of: "zero-dot-force/snake-eyes@4bf8e548150275e481cdd334a11b25c0bb7de6fd"
evidence:
  - ".gitignore"
  - ".opencode/lib/"
---

In this repo, `.opencode/lib/` is tracked vendored uf library code, not build output: the root .gitignore carries a hand-added `!.opencode/lib/` exception directly under the template's `lib/` pattern. Gitignore never applies to already-committed files — the exception's real job is keeping files a future uf upgrade writes under `.opencode/lib/` visible to `git status`/`git add` so they get committed while the tracked plugins import them. Any re-scaffold that regenerates .gitignore must preserve the exception, or new lib modules silently stay uncommitted and fresh clones break.
