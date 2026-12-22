# Merging

Everything from an open pull request to a finished merge. `/open-pr` stops when the PR opens; the
maintainer says when to merge. What CI runs and what the ruleset requires are in [ci.md](ci.md)
("CI/CD", "Branch protection"); this file holds what to do, and the ways CI status has given a
confident wrong answer.

## Is the result for your commit?

- **`gh pr checks <n> --watch` straight after a push watches the previous commit's run.** The new
  run hasn't registered yet, so it prints the old checks green and exits 0. Identical job ids and
  durations across two "runs" are the tell. Confirm the PR head is your commit, then count the
  non-passing runs on it:

  ```bash
  [ "$(git rev-parse HEAD)" = "$(gh pr view <n> --json headRefOid --jq .headRefOid)" ]
  gh api repos/jwh3times/GuardianTracker/commits/$(git rev-parse HEAD)/check-runs \
    --jq '[.check_runs[] | select(.conclusion != "success" and .conclusion != "neutral" and .conclusion != "skipped")] | length'
  ```

  Zero on a sha that equals the PR head is the safe answer.

- **`mergeStateStatus: CLEAN` can come before the checks register.** It means nothing is blocking
  yet, so it is necessary, not sufficient.
- **`--watch` can exit 1 while checks are still pending**, and `--fail-fast` leaves the rest
  `pending`. Read the table, not the exit code. An unattended loop polls
  `gh pr checks <n> --required` until no row is pending, then requires every row to pass.

## Reds that aren't the code

- **Cancelled duplicates.** Two `pull_request` events a few seconds apart cancel each workflow's
  first run (`cancel-in-progress`), and the PR page rolls the cancelled runs up as failures. If
  every red entry is `cancelled` with a `success` sibling on the same sha, re-run the cancelled ones
  (`gh run rerun <id>`) or ignore them.
- **`govulncheck` reads the live vulnerability database**, so a new advisory reddens `Test Go
Services` on `main` and every open PR at once. Grep the failing log for `GO-20`:
  - a module advisory: bump the module (`go get <module>@<fixed>`, `go mod tidy`); it is often
    indirect, so Dependabot won't;
  - a standard-library advisory ("Found in … go1.x.y"): bump the Go patch with
    `go mod edit -toolchain=go<X.Y.Z>` in `backend/api-service/`, then `npm run sync:image-pins`
    (the `golang` builder tag and digest, and the `GOTOOLCHAIN=` pins) and `npm run sync:agents`.
    CI reads the release from `go.mod`; `npm run test:go-toolchain-policy` checks every copy.
    Then re-run `go tool govulncheck ./...`: on the new toolchain it can newly trace a call into a
    module it had listed as required but not called, and that module advisory is fixed on the same
    branch with the module remedy above. On #609, go1.27.4 to go1.27.5 cleared six
    standard-library advisories and surfaced GO-2026-7051 in `golang.org/x/net` v0.60.0, fixed by
    moving it to v0.64.0.

  Fix it on its own branch off `main`, then update the blocked PRs. Before blaming your branch for
  any red `Test Go Services`, check that `main` is green at your merge base
  (`gh run list --workflow ci-cd.yml --branch main`).

- **CodeQL's aggregate check can fail in two seconds** and read like a hiccup. Read the check's
  `.output.title` and the open alerts for the PR
  (`gh api "repos/jwh3times/GuardianTracker/code-scanning/alerts?pr=<n>&state=open"`): on one PR it
  was four new high-severity findings. Alerts here are fixed, never dismissed without the
  maintainer's agreement; when one points at a half-finished migration to a helper, finish the
  migration rather than patching the flagged line. An alert stays open until CodeQL's push
  analysis on `main` finishes.
- **A CodeQL job that fails at "Uploading results"** with no `##[error]` line and no alerts is
  GitHub's upload failing, not the code (all three default-setup jobs on #565, during a GitHub
  outage). Default-setup runs (`dynamic/github-code-scanning/codeql`) can't be re-run, even once
  GitHub recovers: `gh run rerun <id> --failed` answers "This workflow run cannot be retried".
  Push an empty commit to the PR branch (`git commit --allow-empty`), which starts a fresh
  analysis; until one registers, the code-scanning rule keeps the PR from merging.
- **`Browser Visual Regression`'s log opens with hundreds of `curl: (7) Failed to connect to
127.0.0.1 port 8090` lines**: the fake-Bungie readiness loop, which then succeeds. Grep for
  `toHaveScreenshot`, `Snapshot:` or `failed`. First rule out drifted image pins
  (`npm run sync:image-pins -- --check`), which fail the job at browser launch instead.

- **`Browser E2E + Axe` can fail at "Install Playwright Chromium"**, before any test runs, when
  Microsoft's apt repository refuses the runner (#634). The identifying line is:

  ```text
  E: Failed to fetch https://packages.microsoft.com/ubuntu/26.04/prod/dists/resolute/InRelease  403  Forbidden
  ```

  Start a fresh run: `gh pr update-branch <n>` when the PR is behind, which cleared it on #634,
  otherwise `gh run rerun <id> --failed`.

- **`Build Docker Images` can fail at "Set up Docker Buildx"**, before any image builds, when Docker
  Hub is down (#638). The identifying line is:

  ```text
  failed to authorize: failed to fetch oauth token: unexpected status from POST request to https://auth.docker.io/token: 502 Bad Gateway
  ```

  Once Docker Hub is back, start a fresh run the same way; `gh pr update-branch` cleared it on #638.

## Before merging

- **The ruleset requires up-to-date branches, and auto-merge is off.** A `BEHIND` PR needs
  `gh pr update-branch <n>` and a fresh green run, so merge several PRs one at a time: update,
  wait for the required checks, merge, then update the next.
- **The shared-skills PR (`chore/take-skills`, opened by the release App) is rebuilt, not caught
  up.** When `main` moves, the bot rebuilds the branch on the new `main` and force-pushes it, so
  the head that follows `gh pr update-branch` can carry a skills snapshot nobody has read (#577).
  Read the new head's parents
  (`gh api repos/jwh3times/GuardianTracker/commits/<sha> --jq '[.parents[].sha]'`): the
  catch-up's own merge has two, the old head and `main`. A single parent is a new push, which needs
  the maintainer's word to merge again.
- **No branch names a version**, so open PRs merge in any order: each carries only its own
  `changelog.d/` fragment, and catching up with `main` never touches `CHANGELOG.md`. A conflict in
  `CHANGELOG.md` means the branch edited it. Move any entries it added into the branch's fragment:
  `Changelog Version` rejects a version section the branch adds or renumbers and entries it leaves
  in `## [Unreleased]`, though prose such as the policy at the top may change
  ([ci.md](ci.md#cicd) has the full list).
- **Check the branch's base before opening a PR.** `git diff --stat origin/main..HEAD` shows a
  wrong base as unrelated files; `git rebase --onto origin/main <old-base>` fixes it.

## Merging

`gh pr merge <n> --merge --delete-branch`. Merge commits are the only method the ruleset allows.
When the branch is checked out in another worktree, this also removes that worktree and the local
branch; a later `git worktree remove` failing with "is not a working tree" is harmless. Run
`git fetch --prune` afterwards.

## After the merge

- Wait for the version tag, then run `npm run board:blockers` and clear what it lists
  ([issue tracker](issue-tracker.md#project-board)).
- **`version.yml` releases the merge** (Actions → Version, about a minute): one
  `chore(release): v<x.y.z> [skip ci]` commit by the release App on `main` with the section, the
  tag on the merge commit, and a GitHub Release whose body is the section. A merge with no fragment,
  such as Dependabot's, gets a one-bullet section from its PR title. Fast-forward local `main`
  afterwards, since the stamp commit lands on top of the merge. A CodeQL "Push on main" run on the
  stamp commit is expected: `[skip ci]` does not suppress default-setup code scanning. A run that
  ends with "main moved during this run" is benign: the next run releases both merges. Any other
  failure leaves the merge untagged until a later run succeeds, and the next run releases it.

## Dependency pull requests

Half the merge traffic is Dependabot's. When a bot PR is red because the bump needs a companion
change that belongs to it, push the fix onto the bot's branch:

```bash
git fetch origin <dependabot-branch>
git checkout -B fixup FETCH_HEAD
# edit, commit
git push origin fixup:<dependabot-branch>
```

- **Catch it up with `gh pr update-branch <n>`, never `@dependabot rebase` afterwards.** By
  default, Dependabot "will stop rebasing a pull request once extra commits have been pushed to
  it"
  ([managing pull requests](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/managing-pull-requests-for-dependency-updates)),
  and `@dependabot recreate` recreates the PR, "overwriting any edits that have been made to the
  pull request"
  ([comment commands](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-pull-request-comment-commands)).
  What a rebase comment does to your commit is undocumented. A bot PR needs no fragment:
  `Changelog Version` passes it and `version.yml` writes its section from the PR title.
- **`gh pr update-branch` cannot clear a conflict**: it exits 1 with "Cannot update PR branch due
  to conflicts". For a conflicting bot PR that carries your fix, merge `main` in by hand, which
  keeps the fix. When the conflict can't be resolved by hand, comment `@dependabot recreate`, which
  drops the fix, then push the fix again onto the recreated branch. Each step needs the
  maintainer's word.
- **A Node image bump and an `@playwright/test` bump open together conflict once both are fixed**,
  because the fixes edit adjacent `ARG` lines in `frontend/Dockerfile.playwright` (#635). Land the
  docker PR first. Then, on the npm branch, commit the Playwright pin, merge `origin/main`, keep
  `main`'s `NODE_IMAGE` and the branch's `PLAYWRIGHT_IMAGE`, and push once.
- **`/open-pr` works on a bot branch too**, when the fix deserves a better entry than the PR title: it
  writes the branch's fragment. Fetch with `git fetch origin pull/<n>/head`, then rename the
  local branch to the bot branch's name and set its upstream.
- **A fix that belongs on `main` regardless** (a govulncheck advisory reddening every PR) goes on
  its own branch off `main`, not onto a bot branch.
- **`@dependabot` ignore and unignore commands are scoped to the PR's ecosystem and directory**,
  and are dropped silently on a closed PR.
- **Close Dependabot's Go release-candidate proposals** for the builder image, and avoid
  `@dependabot ignore this major version`, which also suppresses the major once it is stable.

The bumps that arrive red, and their fixes:

| Bump               | Why it is red                                                                                                                                                                                                                                              | Fix                                                                                                                                                                                                                              |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Node               | the Node policy wants one exact patch everywhere, and Dependabot edits only two Dockerfiles; its digest can also be single-platform, failing `Build Docker Images`                                                                                         | set `.nvmrc` to the new patch, `npm run sync:image-pins`, then `node --test scripts/node-version-policy.test.mjs`                                                                                                                |
| Node, digest only  | lands green but can leave `Dockerfile.playwright` stale: the policy test compares versions, not digests                                                                                                                                                    | `npm run sync:image-pins -- --check` on every Node bump, green or not                                                                                                                                                            |
| `@playwright/test` | the image pin is in the docker ecosystem, so the npm PR can't move it; the visual job then fails at browser launch                                                                                                                                         | `npm run sync:image-pins`; `Browser E2E + Axe` staying green says nothing, since it installs browsers on the runner                                                                                                              |
| `golang` image tag | Dependabot moves the builder but never `go.mod`'s `toolchain`, and the Go toolchain policy wants the builder on `go.mod`'s release                                                                                                                         | `go mod edit -toolchain=go<X.Y.Z>` in `backend/api-service/` with the proposed release, `npm run sync:image-pins`, then `npm run sync:agents`; re-run `govulncheck` (see [Reds that aren't the code](#reds-that-arent-the-code)) |
| PostgreSQL version | the `docker-compose` ecosystem doesn't move the `Test Go Services` service container, and the pin policy fails on any retired `postgres:<version>` tag left in a tracked file outside the release history, such as `.claude/agents/postgres-specialist.md` | realign `ci-cd.yml`'s service image and edit the authored agent file, then `npm run sync:agents`; `sync:image-pins` doesn't own this pin                                                                                         |

A digest-only `golang` bump needs no companion change: the Go toolchain policy compares the tag, so
`Format Check` passes on the PR as it arrives (#634).

`sync:image-pins` re-resolves every pin, and Microsoft republishes Playwright tags in place, so it
can move the Playwright digest with no version change. Say so in the PR: that image renders the
visual baselines. It can also move a `golang` or `node` digest that another open PR owns, as it did
on #633 and #635 with the `golang` digest in #634. Leave that hunk out of the commit.
