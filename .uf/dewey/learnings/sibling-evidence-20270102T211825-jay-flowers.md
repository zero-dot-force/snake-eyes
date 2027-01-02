---
tag: sibling-evidence
author: jay-flowers
category: pattern
created_at: 2027-01-02T21:18:25Z
identity: sibling-evidence-20270102T211825-jay-flowers
tier: draft
as_of: "zero-dot-force/snake-eyes@4bf8e548150275e481cdd334a11b25c0bb7de6fd"
evidence:
  - ".opencode/lib/review-dispatch-sibling-evidence.ts"
---

Untrusted cross-repo evidence acquisition pattern (snake-eyes .opencode/lib/review-dispatch-sibling-evidence.ts): validate declaration paths by segment (reject absolute, backslash, NUL, and empty/./.. segments); normalize origin URLs to credential-free HTTPS GitHub (no port/query/fragment/username) and re-verify `git remote get-url origin` against the declaration, accepting GitHub's SSH forms as equivalent; constrain clone/cache destinations to realpath-verified project roots, never deriving an allowed root from a symlink target; disable git credential helpers via env (GIT_TERMINAL_PROMPT=0, GCM_INTERACTIVE=never, empty GIT_ASKPASS/SSH_ASKPASS) and pass `--` before positional URL/dest args; run git via execFile argument arrays with a 60s timeout; require evidence files to be git-tracked, realpath-contained in the verified root, size-bounded per file and in total, strict-UTF-8 decoded; reject content containing the reserved untrusted-evidence delimiters; re-verify repository cleanliness and HEAD after reads and discard the whole batch on change; wrap every section in untrusted-content delimiters and never execute it.
