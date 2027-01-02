---
tag: vendoring
author: jay-flowers
category: pattern
created_at: 2027-01-02T21:18:30Z
identity: vendoring-20270102T211830-jay-flowers
tier: draft
as_of: "zero-dot-force/snake-eyes@4bf8e548150275e481cdd334a11b25c0bb7de6fd"
evidence:
  - ".opencode/lib/"
---

When a repo vendors a library folder unchanged from an upstream release, keep the snapshot byte-identical: in-repo refactors such as deduplicating repeated boundary-validation helpers (uniqueArray, boundedUTF8String, YAML-reference rejection, isRecord/isPlainObject guards) fork the vendored source and guarantee merge conflicts on the next upgrade. Structural complaints about vendored code belong upstream; the vendoring repo's only obligation is provenance — pin the source release or commit the snapshot came from.
