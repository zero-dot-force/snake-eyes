---
tag: divisor-entropy
author: jay-flowers
category: pattern
created_at: 2027-01-02T21:18:34Z
identity: divisor-entropy-20270102T211834-jay-flowers
tier: draft
as_of: "zero-dot-force/snake-eyes@4bf8e548150275e481cdd334a11b25c0bb7de6fd"
evidence:
  - ".opencode/lib/"
---

When a PR's changes fall entirely outside the analyzer's module graph (snake-eyes PR #154: only .gitignore + .opencode tooling TypeScript; src/snake_eyes byte-identical base→head), all base→PR structural metric deltas are zero by construction and the divisor-entropy verdict rests on degradation rules plus direct reading. A useful substitute when vibe-check/riprewire is unavailable (riprewire pin mismatch fails closed, exit 2, before reading any source): verify the new modules' import DAG manually — leaf modules with zero or zod-only imports, no import escaping the package directory, no dynamic imports, externals limited to a known set — which gives qualitative cycle and layering assurance the metric gates would otherwise provide.
