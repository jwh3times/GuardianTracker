### Fixed

- `CONTRIBUTING.md`, `docs/agents/ci.md` and the `Changelog Version` job in
  `ci-cd.yml` now describe what the check rejects: a version section added,
  removed, reordered or renumbered, an `[Unreleased]` change that leaves a list
  item, an edit to another merge's fragment, or a fragment that doesn't parse.
  They no longer say it rejects an edit inside a released section, which it
  never did.
- `docs/agents/dependabot.md` and the PostgreSQL pin policy test give the real
  reason the retired-tag sweep skips the release history: it records the tag
  each release ran.
