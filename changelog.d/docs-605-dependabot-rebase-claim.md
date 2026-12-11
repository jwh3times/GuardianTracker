### Fixed

- `docs/agents/merging.md` no longer claims a `@dependabot rebase` comment drops a
  commit someone pushed to a Dependabot branch, which GitHub does not document. It
  keeps the rule to catch such a PR up with `gh pr update-branch` and gives GitHub's
  documented reasons: by default Dependabot stops rebasing a PR once others commit
  to it, and `@dependabot recreate` overwrites any edits. It also says
  `gh pr update-branch` cannot clear a conflict, so a conflicting PR that carries a
  fix takes `@dependabot recreate` and the fix pushed again, on the maintainer's
  word.
