# Contributing to Guardian Tracker

Thanks for your interest in contributing! This guide covers contribution
conventions and the CI contract. [SETUP.md](./SETUP.md) owns local installation,
environment, ports, and runnable validation commands.

By participating in this project you agree to abide by our
[Code of Conduct](./CODE_OF_CONDUCT.md).

## Table of Contents

- [Ways to contribute](#ways-to-contribute)
- [Development setup](#development-setup)
- [Project layout](#project-layout)
- [Branching & pull requests](#branching--pull-requests)
- [Commit messages](#commit-messages)
- [Versioning](#versioning)
- [Formatting](#formatting)
- [Tests & coverage](#tests--coverage)
- [CI gates](#ci-gates)
- [Reporting bugs & requesting features](#reporting-bugs--requesting-features)
- [Security issues](#security-issues)

## Ways to contribute

- **Report a bug** or **request a feature** via [GitHub Issues](https://github.com/jwh3times/GuardianTracker/issues)
  (use the provided templates).
- **Improve documentation** — fixes to `README.md`, `SETUP.md`, `docs/`, this
  guide, or inline comments are always welcome. Keep private runbooks, security
  reviews, and raw research under gitignored `private/`. Detailed
  implementation handoffs live on GitHub Issues and the Project board instead
  (see `AGENTS.md`'s Work Tracking section).
- **Submit code** — pick up an open issue or propose a change. For anything large,
  open an issue first so we can align on the approach before you invest time.

## Development setup

Follow [SETUP.md](./SETUP.md) for prerequisites and all development options. The
recommended full-stack path is:

```powershell
./setup.ps1   # creates missing local configuration from committed examples
```

```powershell
docker compose up --build
```

Use only an API key and public OAuth client ID from the Bungie application;
Guardian Tracker does not use a client secret. See
[SECURITY.md](./SECURITY.md#credential-management) for secret-handling policy.

## Project layout

```text
frontend/                 # React 19 + TypeScript SPA (Vite, TanStack Query)
backend/api-service/      # Go + Gin — OAuth, JWT, Bungie API, manifest, collections
database/init/            # PostgreSQL bootstrap SQL
k8s/                      # Kubernetes manifests + Minikube scripts
.github/workflows/        # CI/CD pipeline
```

For public architecture, read [docs/architecture.md](./docs/architecture.md).
For agent-specific operating context, read **[AGENTS.md](./AGENTS.md)**.

## Branching & pull requests

`main` is protected: **direct pushes are blocked**, and all changes land via pull
request once CI is green.

1. Branch off the latest `main`. Work on an issue carries its number in the
   branch name:

   ```bash
   git switch main && git pull
   git switch -c <type>/<issue#>-<slug>   # e.g. feat/512-wishlist-sort, fix/518-oauth-redirect
   ```

   A change with no issue — a small docs fix or a dependency bump — uses
   `<type>/<slug>`, e.g. `docs/fix-setup-typo`.

2. Make your change, keeping commits focused.
3. Run the formatters and tests locally (see below) before pushing.
4. Open a PR against `main`. Start the body with `Closes #N` when the PR finishes
   the issue, or `Part of #N` when it is one slice of a larger issue that stays
   open — a number in the title alone does not link the issue. Then fill out the
   PR template — describe what changed, why, and how you verified it.
5. Ensure all required status checks pass. The branch must be **up to date with
   `main`** (strict checks) before it can merge.

Keep PRs reasonably small and single-purpose; they are far easier to review and
much more likely to merge quickly.

## Commit messages

Write clear, imperative-mood subject lines that describe the change:

```text
Add wishlist priority sorting to the Collections drawer
Fix OAuth callback dropping the state parameter on retry
```

- Keep the subject to ~72 characters; add a body when the _why_ isn't obvious.
- One logical change per commit where practical.

## Versioning

The root `VERSION` file is the project version source of truth. It must contain a
plain three-part SemVer value in `<major>.<minor>.<build>` form, such as
`1.18.0`.

Every merge to `main` creates an annotated tag and GitHub Release named
`v<major>.<minor>.<build>`. The workflow auto-increments the build number within
the current major/minor line. When bumping major or minor, build `0` is valid: if
`VERSION` is `1.0.0` and no `v1.0.*` tag exists yet, the release remains
`v1.0.0` instead of being forced to `v1.0.1`.

A branch never edits `CHANGELOG.md` and never names the version its merge will
mint. It writes its entries to its own `changelog.d/<branch-slug>.md` fragment
(see [`changelog.d/README.md`](./changelog.d/README.md)); `/open-pr` does this for
you. After the merge, `.github/workflows/version.yml` stamps the fragment into the
merge's dated section, tags the merge commit and creates the release (ADR 0027). A
PR with no fragment gets a one-line section from its title.

## Formatting

Formatting is enforced in CI (`format-check`). Run the formatters before pushing:

```powershell
# Frontend (from frontend/)
npm run format          # writes Prettier formatting
npm run format:check    # verifies without writing (what CI runs)

# Repo markdown — README, SETUP, docs/, .claude/, k8s/ (from the repo root)
# The frontend-scoped run above cannot reach these files.
./frontend/node_modules/.bin/prettier --write "**/*.md"
./frontend/node_modules/.bin/prettier --check "**/*.md"   # what CI runs

# Go service (from backend/api-service/)
gofmt -w .
```

## Tests & coverage

Coverage thresholds are enforced in CI:

- **Frontend**: lines ≥70%, branches ≥65% (Vitest).
- **Go services**: statement coverage ≥60% (with the race detector).

Run the relevant local commands from
[SETUP.md → Tests and Checks](./SETUP.md#tests-and-checks). Browser tests have
additional process-isolation and Linux-baseline requirements documented in
[frontend/README.md → Browser Tests](./frontend/README.md#browser-tests); that
guide is their canonical owner.

## CI gates

Every PR must pass these GitHub Actions jobs before it can merge:

| Check                   | What it does                                                                                                                                                                                                                                                                                                                                 |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Format Check**        | Prettier (frontend) + Prettier (repo markdown) + `gofmt` (Go) — fails if anything is unformatted; also the repository policy tests (`npm run test:policy`), the agent-mirror sync check (`npm run sync:agents:check`) and the agent tool-neutrality lint (`npm run lint:agents`)                                                             |
| **Test Frontend**       | type-check, lint, Vitest with coverage thresholds, production build                                                                                                                                                                                                                                                                          |
| **Test Go Services**    | `go vet`, Staticcheck 2026.2.2, declared `govulncheck` v1.6.0 via `go tool`, `go test -race` with the coverage gate; DB integration tests against Postgres                                                                                                                                                                                   |
| **Build Docker Images** | builds both production Docker images (build validation; no push)                                                                                                                                                                                                                                                                             |
| **Browser E2E + Axe**   | Playwright functional and axe accessibility suite against the hermetic stack (`.github/workflows/browser.yml`)                                                                                                                                                                                                                               |
| **Changelog Version**   | PR-only; fails if a `changelog.d/` fragment doesn't parse, or the branch adds, removes, reorders or renumbers a `CHANGELOG.md` version section (a backfill for an already-tagged version excepted), changes `## [Unreleased]` and leaves a list item in it, or edits or deletes a fragment already on `main` (`scripts/check-changelog.mjs`) |

Third-party actions in `.github/workflows/` must use a reviewed 40-character
commit SHA followed by a `# vX.Y.Z` release comment. The format job tests this
policy, and the `github-actions` Dependabot configuration updates the SHA and
comment together when a newer allowed release is available.

CodeQL also scans the repo on every PR via GitHub's default setup; for human PRs it
is enforced through a code-scanning merge rule rather than as a required status
check. See [CI/CD in docs/agents/ci.md](./docs/agents/ci.md) for the full explanation, including
how Dependabot PRs are handled.

`Browser E2E + Axe` runs in the separate browser workflow and is a required
check. `Browser Visual Regression`, in the same workflow, reports failures
normally but remains advisory.

## Reporting bugs & requesting features

Use the issue templates:

- **Bug report** — steps to reproduce, expected vs. actual, environment.
- **Feature request** — the problem you're trying to solve and your proposed solution.

Search existing issues first to avoid duplicates.

## Security issues

**Do not open a public issue for security vulnerabilities.** Follow the process in
[SECURITY.md](./SECURITY.md) — email the maintainer directly. You can expect a
response within 72 hours.
