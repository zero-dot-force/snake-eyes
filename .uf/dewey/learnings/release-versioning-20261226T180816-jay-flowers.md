---
tag: release-versioning
author: jay-flowers
category: pattern
created_at: 2026-12-26T18:08:16Z
identity: release-versioning-20261226T180816-jay-flowers
tier: draft
as_of: "snake-eyes@85d6b052f075ceafc643d02ebc2ecaf9c31f691f"
evidence:
  - "dewey:.github/workflows/release.yml"
  - "https://github.com/zero-dot-force/snake-eyes/pull/97"
---

In snake-eyes the published package version comes from the release workflow's dispatch tag: the publish job in .github/workflows/release.yml rewrites __version__ in src/snake_eyes/__init__.py at build time (main permanently holds the 0.0.0.dev0 sentinel; the tag-derived override is never committed), and both the PyPI upload and the GitHub release are created from that tag. Any hardcoded package-version reference in docs therefore goes stale on main between releases by construction — and since pyproject.toml sets readme = "README.md", a stale version in the README also renders on the PyPI project page. Docs should use versionless status headings and let release artifacts (PyPI, GitHub Releases, badges) carry the version. Constitution-pinned protocol versions ("protocol v1.1.0") are constants, not package versions, and are exempt.
