### Changed

- `docs/agents/merging.md` now says to read the shared-skills PR's head after
  catching it up with `main`. The bot rebuilds that branch and force-pushes
  it when `main` moves, so a head with one parent, not the two-parent catch-up
  merge, carries changes nobody has approved yet.

### Fixed

- `docs/agents/merging.md` no longer says `Changelog Version` rejects any edit
  to `CHANGELOG.md`. It names what the check rejects: a version section the
  branch adds or renumbers, and entries left in `[Unreleased]`.
