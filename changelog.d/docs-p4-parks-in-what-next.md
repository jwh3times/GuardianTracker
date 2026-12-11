### Fixed

- `docs/agents/issue-tracker.md` now says the board's `P4 — Parked` priority parks an
  issue, and `P1` to `P3` only order work. The shared skills taken in #606 count a
  priority value as parked only where this setting says so, so without it
  `/what-next` ranked parked items as live work. `AGENTS.md`'s ready frontier now
  leaves out `P4 — Parked` issues to match.
