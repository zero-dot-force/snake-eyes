---
tag: agent-permissions
author: jay-flowers
category: gotcha
created_at: 2026-12-27T21:48:16Z
identity: agent-permissions-20261227T214816-jay-flowers
tier: draft
as_of: "snake-eyes@0261a7ebb6020b01edeb7fbcf607f2a73e555467"
---

A `?`-quantified bash-allowlist glob for `rm` does not bound paths the way character-count arithmetic suggests. Under OpenCode's permission matcher, `?` matches any single character including `/`, so a suffix beginning with `/` terminates the glob's fixed prefix component early — and the fixed prefix component itself (e.g. `/tmp/vibe-entropy.`, no suffix) becomes a squatting target in the world-writable temp directory: any local user can plant it as a directory or symlink, and an injected agent can plant it itself via an unbounded creation entry such as `git worktree add *`. Once planted, a ten-`?` glob authorizes `rm -rf` of top-level system paths (`/../../etc` is exactly ten characters), turning the "bounded to /tmp" claim into arbitrary-path deletion given prompt injection. Two corollaries: prompt-level validation of captured tool output constrains only the honest path (the allowlist is the layer injection actually reaches), and a suffix *without* a leading `/` is often harmless because its leading dots are absorbed into a nonexistent path component — so the real residual and the intuitive example are usually opposites. The structurally sound alternative for agent workspace cleanup is no `rm` entry at all: clean the registered worktree with `git worktree remove --force` + `git worktree prune` and leave inert temp data to the OS reaper.
