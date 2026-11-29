### Fixed

- `docs/agents/issue-tracker.md` no longer tells agents to add and edit board
  items with `gh project item-add` and `gh project item-edit`, which the shared
  skills forbid. It gives the board script's `fields`, `file`, `set` and `get`
  commands, says writes need the `gh` token's `project` scope, and keeps only
  the pitfalls that still apply to reading `gh project item-list` directly.
