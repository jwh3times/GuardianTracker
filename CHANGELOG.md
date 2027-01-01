# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Guardian Tracker uses the SemVer target version in `VERSION`; every merge to
`main` is stamped with an annotated version tag and GitHub Release such as
`v1.2.7`. One merge to `main` produces exactly one version, so each released
section below corresponds to a single merged pull request. Branches never edit
this file: each writes its entries to `changelog.d/`, and
`.github/workflows/version.yml` stamps them into the section for the version its
merge mints.

Older release notes are retained in [1.0–1.1](docs/changelog/1.0-1.1.md) and [0.x](docs/changelog/0.x.md).

## [Unreleased]

No unreleased changes.

## [1.18.216] - 2027-01-01

### Changed

- Merge pull request #655 from jwh3times/chore/take-skills (#655)

## [1.18.215] - 2027-01-01

### Changed

- chore: bump the `npm-minor-and-patch` group across 1 directory with 3 updates (#657)

## [1.18.214] - 2027-01-01

### Changed

- chore: bump the `go-minor-and-patch` group across 1 directory with 2 updates (#656)

## [1.18.213] - 2026-12-29

### Changed

- Merge pull request #652 from jwh3times/chore/take-skills (#652)

## [1.18.212] - 2026-12-29

### Changed

- chore: bump `github.com/jackc/pgx/v5` from `5.13.0` to `5.14.0` in `/backend/api-service` in the go-minor-and-patch group (#649)

## [1.18.211] - 2026-12-28

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#651)

## [1.18.210] - 2026-12-28

### Changed

- chore: bump the `npm-minor-and-patch` group in `/frontend` with 2 updates (#650)

## [1.18.209] - 2026-12-27

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#648)

## [1.18.208] - 2026-12-27

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#647)

## [1.18.207] - 2026-12-25

### Changed

- chore: bump the `npm-minor-and-patch` group across 1 directory with 3 updates (#646)

## [1.18.206] - 2026-12-23

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#644)

## [1.18.205] - 2026-12-23

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#643)

## [1.18.204] - 2026-12-22

### Fixed

- The `[0.2.0]` link in `docs/changelog/0.x.md` opens a GitHub comparison instead of a 404. It
  compared from `v0.1.0`, a tag that does not exist, and now compares from `v0.1.0.8`, the release
  before it.

## [1.18.203] - 2026-12-22

### Changed

- `docs/agents/merging.md` now says to merge `main` in by hand when a Dependabot PR that
  carries a pushed fix conflicts, with `@dependabot recreate` as the fallback, because
  recreating drops the fix. It gives the steps for a Node image bump and an
  `@playwright/test` bump that are open together, which conflict in
  `frontend/Dockerfile.playwright`.
- `docs/agents/merging.md` describes two CI failures the code does not cause, each with the
  log line that identifies it and how to clear it: Microsoft's apt repository answering 403
  in `Browser E2E + Axe`, and a Docker Hub outage in `Build Docker Images`.
- `docs/agents/merging.md` and `docs/agents/dependabot.md` warn that `npm run sync:image-pins`
  can also move a digest that another open PR owns, and say to leave it out of the commit.

### Fixed

- The Dependabot guidance no longer says every `golang` image bump fails `Format Check`. Only
  a tag bump does: a digest-only bump passes and needs no companion change. The comments in
  `.github/dependabot.yml` and `scripts/sync-image-pins.mjs` say the same.
- `docs/agents/dependabot.md` says a digest-only image bump can arrive as its own PR, outside
  its group.
- `docs/agents/environment.md` calls Node 26 an LTS line, instead of a Current line waiting for
  its October 28, 2026 transition.

## [1.18.202] - 2026-12-22

### Changed

- chore: bump `actions/create-github-app-token` from `3.4.0` to `3.5.0` in the actions-minor-and-patch group (#638)

## [1.18.201] - 2026-12-22

### Changed

- chore: bump the `npm-minor-and-patch` group in `/frontend` with 3 updates (#639)

## [1.18.200] - 2026-12-21

### Changed

- chore: bump the `npm-minor-and-patch` group in `/frontend` with 7 updates (#635)

## [1.18.199] - 2026-12-21

### Changed

- chore: bump the `docker-minor-and-patch` group across 2 directories with 2 updates (#633)

## [1.18.198] - 2026-12-21

### Changed

- chore: bump `golang` from `116c17d` to `8a75a68` in `/backend/api-service` (#634)

## [1.18.197] - 2026-12-21

### Changed

- chore: bump `postgres` from `19.0-alpine3.24` to `19.0-alpine3.24` (#632)

## [1.18.196] - 2026-12-21

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#636)

## [1.18.195] - 2026-12-21

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#631)

## [1.18.194] - 2026-12-18

### Changed

- chore: bump the `npm-minor-and-patch` group in `/frontend` with 4 updates (#630)

## [1.18.193] - 2026-12-18

### Changed

- chore: bump the `npm-minor-and-patch` group in `/frontend` with 2 updates (#629)

## [1.18.192] - 2026-12-18

### Changed

- chore: bump `github.com/mattn/go-sqlite3` from `1.14.54` to `1.14.55` in `/backend/api-service` in the go-minor-and-patch group (#628)

## [1.18.191] - 2026-12-16

### Changed

- chore: bump `jsdom` from `31.2.0` to `31.3.0` in `/frontend` in the npm-minor-and-patch group (#627)

## [1.18.190] - 2026-12-16

### Changed

- chore: bump `golang.org/x/vuln` from `1.6.0` to `1.11.0` in `/backend/api-service` in the go-minor-and-patch group (#626)

## [1.18.189] - 2026-12-15

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#625)

## [1.18.188] - 2026-12-15

### Changed

- chore: bump `postcss` from `8.5.34` to `8.5.35` in `/frontend` in the npm-minor-and-patch group (#624)

## [1.18.187] - 2026-12-15

### Changed

- chore: bump `github.com/mattn/go-sqlite3` from `1.14.53` to `1.14.54` in `/backend/api-service` in the go-minor-and-patch group (#623)

## [1.18.186] - 2026-12-15

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#622)

## [1.18.185] - 2026-12-14

### Changed

- chore: bump the `npm-minor-and-patch` group in `/frontend` with 6 updates (#621)

## [1.18.184] - 2026-12-14

### Changed

- chore: bump `node` from `26.14.0-alpine3.24` to `26.15.0-alpine3.24` in `/frontend` in the docker-minor-and-patch group across 1 directory (#620)

## [1.18.183] - 2026-12-14

### Changed

- chore: bump `postgres` from `19.0-alpine3.24` to `19.0-alpine3.24` (#619)

## [1.18.182] - 2026-12-14

### Changed

- chore: bump `dpage/pgadmin4` from `9.19` to `9.20` in the compose-minor-and-patch group (#618)

## [1.18.181] - 2026-12-13

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#616)

## [1.18.180] - 2026-12-13

### Security

- The release App's private key, `RELEASE_APP_PRIVATE_KEY`, is now an environment secret of the
  `release` environment, whose deployment-branch policy admits only `main`, instead of a
  repository secret that a workflow on any branch could read. The `Version` job declares
  `environment: release` to read it; the workflow header and `docs/agents/ci.md` say where the
  key lives and why.

## [1.18.179] - 2026-12-12

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#615)

## [1.18.178] - 2026-12-11

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#614)

## [1.18.177] - 2026-12-11

### Fixed

- `docs/agents/issue-tracker.md` now says the board's `P4 — Parked` priority parks an
  issue, and `P1` to `P3` only order work. The shared skills taken in #606 count a
  priority value as parked only where this setting says so, so without it
  `/what-next` ranked parked items as live work. `AGENTS.md`'s ready frontier now
  leaves out `P4 — Parked` issues to match.

## [1.18.176] - 2026-12-11

### Fixed

- `docs/agents/merging.md` no longer claims a `@dependabot rebase` comment drops a
  commit someone pushed to a Dependabot branch, which GitHub does not document. It
  keeps the rule to catch such a PR up with `gh pr update-branch` and gives GitHub's
  documented reasons: by default Dependabot stops rebasing a PR once others commit
  to it, and `@dependabot recreate` overwrites any edits. It also says
  `gh pr update-branch` cannot clear a conflict, so a conflicting PR that carries a
  fix takes `@dependabot recreate` and the fix pushed again, on the maintainer's
  word.

## [1.18.175] - 2026-12-11

### Changed

- `docs/agents/merging.md` now says to re-run `go tool govulncheck ./...` after a
  standard-library fix moves the Go toolchain, and to fix any module advisory the
  new scan traces on the same branch. On #609, moving to go1.27.5 surfaced
  GO-2026-7051 in `golang.org/x/net`. The `golang` image fix in its Dependabot
  table and `docs/agents/dependabot.md` point to that step.

### Fixed

- The Go modules comment in `.github/dependabot.yml` no longer names Go 1.26.x. It
  points to `go.mod`'s `toolchain` line, which holds the release the API builds on.

## [1.18.174] - 2026-12-11

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#606)

## [1.18.173] - 2026-12-11

### Changed

- chore: bump the `npm-minor-and-patch` group in `/frontend` with 4 updates (#608)

## [1.18.172] - 2026-12-11

### Security

- The Go toolchain moved from 1.27.4 to 1.27.5: `go.mod`'s `toolchain`, the `golang` builder
  image in `backend/api-service/Dockerfile` and the documented `GOTOOLCHAIN=` Staticcheck lines.
  It clears six Go standard-library advisories in `net/http`, its HTTP/2 transport,
  `mime/multipart` and `encoding/json` (GO-2026-7037, GO-2026-7038, GO-2026-7039, GO-2026-7049,
  GO-2026-7051 and GO-2026-7052), which turned `govulncheck` in **Test Go Services** red on `main`
  and every open pull request. `govulncheck` traced them through the Bungie client's downloads.
- `golang.org/x/net` moved from 0.60.0 to 0.64.0 for GO-2026-7051, excessive CPU use in IDNA
  processing, which `govulncheck` traces through the Bungie client once the API builds on
  Go 1.27.5. Its requirements move the indirect `golang.org/x/crypto`, `mod`, `sync`, `sys`,
  `telemetry`, `text` and `tools` modules forward with it.

## [1.18.171] - 2026-12-11

### Changed

- chore: bump `@tanstack/react-query` from `5.108.4` to `5.108.5` in `/frontend` in the npm-minor-and-patch group (#607)

## [1.18.170] - 2026-12-08

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#604)

## [1.18.169] - 2026-12-08

### Changed

- chore: bump `msw` from `3.0.8` to `3.0.9` in `/frontend` in the npm-minor-and-patch group (#603)

## [1.18.168] - 2026-12-08

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#602)

## [1.18.167] - 2026-12-07

### Changed

- chore: bump the `npm-minor-and-patch` group in `/frontend` with 7 updates (#601)

## [1.18.166] - 2026-12-07

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#598)

## [1.18.165] - 2026-12-07

### Changed

- chore: bump `alpine` from `3.24.4` to `3.25.0` in `/backend/api-service` in the docker-minor-and-patch group across 1 directory (#600)

## [1.18.164] - 2026-12-07

### Changed

- chore: bump `actions/setup-node` from `7.1.0` to `7.2.0` in the actions-minor-and-patch group (#599)

## [1.18.163] - 2026-12-04

### Changed

- chore: bump `node` from `26.13.1-alpine3.24` to `26.14.0-alpine3.24` in `/frontend` in the docker-minor-and-patch group across 1 directory (#596)

## [1.18.162] - 2026-12-04

### Changed

- chore: bump the `npm-minor-and-patch` group in `/frontend` with 3 updates (#597)

## [1.18.161] - 2026-12-04

### Changed

- chore: bump `github.com/golang-jwt/jwt/v5` from `5.3.1` to `5.4.0` in `/backend/api-service` in the go-minor-and-patch group (#595)

## [1.18.160] - 2026-12-03

### Changed

- The local Vite dev server and `vite preview` now use `strictPort`: when port `5273` is already taken, Vite fails at start instead of moving to the next free port, which the OAuth redirect and the API's CORS allow-list would reject. Preview stays on `5273`, the only origin those accept locally. `SETUP.md#ports` describes the stack's slot in a shared local port allocation, reserves the block `41100`–`41199` for new local ports, and adds the test Postgres (`5533`), the fake Bungie e2e host (`8090`) and the preview server to its port table.

## [1.18.159] - 2026-12-03

### Changed

- chore: bump `@tanstack/react-virtual` from `3.14.28` to `3.14.30` in `/frontend` in the npm-minor-and-patch group (#593)

## [1.18.158] - 2026-11-30

### Changed

- chore: bump the `npm-minor-and-patch` group in `/frontend` with 10 updates (#592)

## [1.18.157] - 2026-11-30

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#591)

## [1.18.156] - 2026-11-29

### Fixed

- `docs/agents/issue-tracker.md` no longer tells agents to add and edit board
  items with `gh project item-add` and `gh project item-edit`, which the shared
  skills forbid. It gives the board script's `fields`, `file`, `set` and `get`
  commands, says writes need the `gh` token's `project` scope, and keeps only
  the pitfalls that still apply to reading `gh project item-list` directly.

## [1.18.155] - 2026-11-28

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#585)

## [1.18.154] - 2026-11-28

### Fixed

- `AGENTS.md` no longer says a read-only agent's generated Codex file gets
  `sandbox_mode = "read-only"`. It says the read-only fact survives only as a
  line opening the agent's `developer_instructions`, which nothing enforces,
  since Codex ignores `sandbox_mode` in a custom agent file.

## [1.18.153] - 2026-11-28

### Changed

- `docs/agents/merging.md` now says to read the shared-skills PR's head after
  catching it up with `main`. The bot rebuilds that branch and force-pushes
  it when `main` moves, so a head with one parent, not the two-parent catch-up
  merge, carries changes nobody has approved yet.

### Fixed

- `docs/agents/merging.md` no longer says `Changelog Version` rejects any edit
  to `CHANGELOG.md`. It names what the check rejects: a version section the
  branch adds or renumbers, and entries left in `[Unreleased]`.

## [1.18.152] - 2026-11-28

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

## [1.18.151] - 2026-11-28

### Fixed

- The open-pr settings' Fast checks list now says the frontend Vitest suite
  (`npm test -- --coverage`) takes about 30 seconds on CI and up to a minute
  on Windows, instead of about 10 seconds.

## [1.18.150] - 2026-11-28

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#577)

## [1.18.149] - 2026-11-28

### Fixed

- `SETUP.md` and `SECURITY.md` link PostgreSQL's current libpq SSL
  documentation instead of PostgreSQL 18's, which the stack stopped running
  when it moved to PostgreSQL 19. The `current` link follows later majors
  without another edit.

## [1.18.148] - 2026-11-28

### Fixed

- The open-pr settings' Fast checks list now says the repository policy
  tests (`npm run test:policy`) take about 40 seconds on CI and up to two
  minutes on Windows, instead of about 20 seconds. They stay in the local
  list, which keeps a suite that finishes in about two minutes.

## [1.18.147] - 2026-11-28

### Fixed

- Two code comments that still sent readers to `AGENTS.md` for rules it no
  longer holds now point where those rules live. The `.gitignore` comment on
  `.playwright-mcp/` points at the MCP servers agent doc, and the Collections
  data-access contract tests credit their "tests exercise the new seam rather
  than duplicating its data" rule to the development-flow doc's rules for
  architecture-deepening slices. Comments only; no behavior changes.

## [1.18.146] - 2026-11-28

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#573)

## [1.18.145] - 2026-11-27

### Changed

- The workspace settings' Dev stack no longer lists `docker compose down -v`
  as never run, beside the volume deletes the guard denies. It is a command an
  agent runs only when the user asks for it by name, never as a way of
  stopping the stack, matching the guard's Ask rule; a PostgreSQL major does
  not need it. `AGENTS.md`'s Compose commands mark it the same way and point at
  the Dev stack rules before stopping the stack or wiping a volume.

## [1.18.144] - 2026-11-27

### Changed

- The CI agent doc's branch-protection section now matches the live ruleset:
  it covers `main` and `release/**`, and names strict up-to-date checks, merge
  commits as the only merge method, required review-thread resolution, Copilot
  code review on every push, the code-quality rule, and the deletion and
  force-push protections, linking the merging guide for what they mean when
  landing.
- The `postgres-specialist` agent calls its example a pinned version rather
  than a digest, and points at the `docker-containers` agent's "Pin
  maintenance" section, where the PostgreSQL pin guidance lives, instead of a
  "When updating PostgreSQL" section that does not exist.

## [1.18.143] - 2026-11-27

### Changed

- `CONTEXT.md` now defines **Shared read** (`sharedread.Group`), the seam
  through which concurrent reads for one key join a single detached load, a
  **flight**, and says what the Group owns and what its owners keep. The
  architecture doc's Collections, Records and request-logging passages use
  "flight" where they said "in-flight registry" or "shared load", and link the
  new term.

## [1.18.142] - 2026-11-27

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#570)

## [1.18.141] - 2026-11-27

### Changed

- chore: bump the `npm-minor-and-patch` group in `/frontend` with 2 updates (#572)

## [1.18.140] - 2026-11-27

### Changed

- chore: bump `postgres` from `19.0-alpine3.24` to `19.0-alpine3.24` (#571)

## [1.18.139] - 2026-11-26

### Changed

- Merge pull request #569 from jwh3times/dependabot/npm_and_yarn/frontend/npm-minor-and-patch-b43c1c169a (#569)

## [1.18.138] - 2026-11-25

### Fixed

- `scripts/postgres-pin-policy.test.mjs` now catches a broken release-history exemption in its
  retired PostgreSQL tag sweep (#546). Dropping the trailing `/` from `changelog.d/`, or matching
  `changelog.d/` anywhere in a path, used to pass, because no negative case shared the prefix
  without being inside the folder. Deleting the exemption from the sweep was caught only while
  `CHANGELOG.md` happened to quote a retired tag. The sweep is now `retiredReferences`, and a
  fixture test checks that release history is skipped and that the same tag anywhere else is
  reported.

## [1.18.137] - 2026-11-25

### Changed

- chore: bump `@testing-library/jest-dom` from `7.0.1` to `8.0.0` in `/frontend` in the testing-library group across 1 directory (#560)

## [1.18.136] - 2026-11-25

### Changed

- chore: bump the `npm-minor-and-patch` group across 1 directory with 3 updates (#566)

## [1.18.135] - 2026-11-25

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#563)

## [1.18.134] - 2026-11-25

### Changed

- `docs/agents/merging.md` now covers a CodeQL job that fails at "Uploading results" with no error
  line and no alerts. That is GitHub's upload failing, not the code. A default-setup CodeQL run
  cannot be re-run ("This workflow run cannot be retried"), so an empty commit on the PR branch
  starts a fresh analysis. Until one registers, the code-scanning rule keeps the PR from merging.

## [1.18.133] - 2026-11-25

### Changed

- The API module's `go.mod` is now the one place the Go release is written: its `toolchain` line,
  or its `go` line once Go drops the `toolchain` line, always an exact `X.Y.Z`. CI's `setup-go`
  steps read it with `go-version-file`, and `GO_VERSION` is gone from both workflows.
  `npm run sync:image-pins` now also writes the `golang` builder image's tag and digest and every
  documented `GOTOOLCHAIN=` Staticcheck pin from it, so moving Go is
  `go mod edit -toolchain=go<X.Y.Z>` in `backend/api-service/`, then `npm run sync:image-pins` and
  `npm run sync:agents`. `scripts/go-toolchain-policy.test.mjs` fails **Format Check** when any
  copy drifts and names that fix (#564).
- Dependabot now proposes only patch releases of the `golang` builder image. It proposes only the
  highest tag, so a new Go minor would otherwise hide the next patch of the current one. Moving to
  a new Go minor, which can also need a newer Staticcheck, is a deliberate change.
- The Playwright image's `node:26.13.1-bookworm-slim` base was republished under the same tag; its
  digest in `frontend/Dockerfile.playwright` is refreshed. The visual baselines render in this
  image.

## [1.18.132] - 2026-11-25

### Changed

- Staticcheck moved from 2026.1 to 2026.2.2 in CI and the documented local command. 2026.1 cannot
  read Go 1.27's standard library and analyzes nothing on it; 2026.2 added Go 1.27 support.

### Fixed

- The API service is now tested on the same Go release that builds the image that ships. The
  Docker builder had moved to Go 1.27.4 through Dependabot while every CI test still ran on Go
  1.26.11. `go.mod`'s `toolchain`, `GO_VERSION` in both workflows and the documented
  `GOTOOLCHAIN=` lines now name 1.27.4, and `scripts/go-toolchain-policy.test.mjs` fails
  **Format Check** when a `golang` builder tag in `backend/api-service/Dockerfile` names any other
  release, or a floating tag. A Dependabot `golang` bump now needs the other pins moved on its
  branch (`docs/agents/dependabot.md`). The shipped binary is unchanged (#544).

## [1.18.131] - 2026-11-25

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#559)

## [1.18.130] - 2026-11-24

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#558)

## [1.18.129] - 2026-11-24

### Fixed

- The agent notes on PostgreSQL major upgrades (`docs/agents/dependabot.md`, and the reason text
  of the `docker compose down -v` rule in `docs/agents/guard.md`) again say that a new major
  refuses to start on the volume. v1.18.128 wrongly said it starts beside the old cluster. The
  18+ image's entrypoint exits when it finds an older major's `PG_VERSION` under
  `/var/lib/postgresql/*/docker`, which happened on the move to PostgreSQL 19. The upgrade step is
  now to stop `postgres`, move the old cluster to `<X>/docker.pre-<N>` inside the volume (intact
  and reversible), start the stack, and re-enter the local data worth keeping. No application
  behavior changes.

## [1.18.128] - 2026-11-24

### Fixed

- The agent notes on PostgreSQL major upgrades (`docs/agents/dependabot.md`, and the reason text of
  the `docker compose down -v` rule in `docs/agents/guard.md`) no longer say that a new major
  refuses to start on the old data directory or that the volume must be wiped. The 18+ images keep
  each major's cluster in its own subdirectory of the `postgres-data` volume, so a new major starts
  on an empty cluster beside the old one, which stays intact. The upgrade step is now to log in and
  re-enter the local data worth keeping, never `docker compose down -v`. No application behavior
  changes.

## [1.18.127] - 2026-11-24

### Changed

- chore: bump `postgres` from `18.6-alpine3.24` to `19.0-alpine3.24` (#537)

## [1.18.126] - 2026-11-24

### Changed

- chore: bump the `npm-minor-and-patch` group across 1 directory with 10 updates (#538)

## [1.18.125] - 2026-11-24

### Changed

- chore: bump `actions/create-github-app-token` from `3.3.0` to `3.4.0` in the actions-minor-and-patch group (#536)

## [1.18.124] - 2026-11-24

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#553)

## [1.18.123] - 2026-11-23

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#552)

## [1.18.122] - 2026-11-23

### Changed

- docs(agents): add the test-proof settings and the Due board field (#551)

## [1.18.121] - 2026-11-23

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#550)

## [1.18.120] - 2026-11-23

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#549)

## [1.18.119] - 2026-11-23

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#548)

## [1.18.118] - 2026-11-23

### Changed

- Every Claude Code agent definition in `.claude/agents/` now sets `model: inherit`, so a subagent
  runs on the model of the session that launched it instead of a pinned Sonnet or Opus. The Codex
  mirrors are unchanged, because the generator drops `model:`. No application behavior changes.

## [1.18.117] - 2026-11-23

### Added

- `docs/agents/guard.md` holds this repository's own rules for the shared guard hook
  (`scripts/guard.mjs`), on top of the rules it applies everywhere. It denies removing or pruning
  Docker volumes, a profiled `docker compose --profile test|e2e down` (which takes the main stack
  down too) and `npx skills update`. It asks before `docker compose down -v`, stopping the main
  stack, `k8s/shutdown.ps1` and `minikube delete`, and protects `private/`, the plaintext env and
  secret targets, keys and certificates, the machine-local 1Password reference and bootstrap
  folders, local Compose and editor settings, and `node_modules/`. The docs map lists the new file.
  No application behavior changes.

## [1.18.116] - 2026-11-23

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#541)

## [1.18.115] - 2026-11-23

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#540)

## [1.18.114] - 2026-11-23

### Changed

- `AGENTS.md` fits Codex's 32 KiB instruction budget again (52,347 bytes down to 27,808), so a
  Codex session reads the whole file instead of silently losing its last third. Reference detail
  moved to the doc that owns its topic: CI/CD, branch protection and the policy
  tests to `docs/agents/ci.md`; the private workspace, `main` sync, Node pin and runtime values
  table to `docs/agents/environment.md`; the shared MCP servers to `docs/agents/mcp.md`; the auth
  behavior to preserve and application logging to `docs/agents/security-and-logging.md`; the
  "Rules for every architecture-deepening slice" to `docs/agents/dev-flow.md`; the Staticcheck and
  Go coverage notes to `docs/agents/local-runs.md`; the documentation rules to
  `docs/agents/docs.md`; and the known limitations to `docs/architecture.md`. `AGENTS.md` keeps a
  pointer naming when to read each one, and the Doc map records the 30,000-byte limit.
  ADR 0028 records the decision and supersedes ADR 0022 in part. No application behavior changes.

## [1.18.113] - 2026-11-22

### Changed

- Take the latest shared skills and scripts from `jwh3times/skills` (#535)

## [1.18.112] - 2026-11-22

### Fixed

- A PostgreSQL tag bump can go green again: the PostgreSQL pin policy
  (`scripts/postgres-pin-policy.test.mjs`) no longer reports the tags quoted in the release history
  (`CHANGELOG.md`, `changelog.d/`, `docs/changelog/`) as retired references. Released sections
  record the image each release ran and no branch may edit them, so every tag bump failed
  `Format Check` with no way to fix it (#515). The sweep still covers every other tracked text
  file. No application behavior changes.

## [1.18.111] - 2026-11-22

### Changed

- `THIRD_PARTY_NOTICES.md` no longer lists the skills installed from `jwh3times/skills` by hand,
  a list that had gone stale (it missed `land` and `dependabot`); it points to the
  `shared-skills` block in `AGENTS.md` instead. The attribution and license notices are unchanged.
  No application behavior changes.

## [1.18.110] - 2026-11-22

### Changed

- The docs map in `docs/agents/docs.md` no longer keeps its own list of the skills installed from
  `jwh3times/skills`, which had gone stale (it missed `land` and `dependabot`); it points to the
  `shared-skills` block in `AGENTS.md` instead. No application behavior changes.

## [1.18.109] - 2026-11-22

### Added

- `docs/agents/dependabot.md` gives the shared `dependabot` review skill this
  repository's facts: the bumps reviewed in full even below a major (a `postgres`
  tag change, `@playwright/test`, the frontend `node` image, `@testing-library/jest-dom`),
  how CI installs each manifest, where each dependency is used, the stack facts a
  verdict must not get wrong, and the known fix for each bump that arrives red
  (`npm run sync:image-pins` for Playwright and Node, the CI service-container
  realignment for PostgreSQL). The docs map lists it. No application behavior
  changes.

## [1.18.108] - 2026-11-22

### Changed

- Take the latest shared skills and scripts from jwh3times/skills (#530)

## [1.18.107] - 2026-11-21

### Changed

- Take the latest shared skills and scripts from jwh3times/skills (#529)

## [1.18.106] - 2026-11-21

### Changed

- Take the latest shared skills and scripts from jwh3times/skills (#528)

## [1.18.105] - 2026-11-21

### Changed

- Take the latest shared skills and scripts from jwh3times/skills (#527)

## [1.18.104] - 2026-11-21

### Changed

- Take the latest shared skills and scripts from jwh3times/skills (#526)

## [1.18.103] - 2026-11-21

### Changed

- Take the latest shared skills and scripts from jwh3times/skills (#525)

## [1.18.102] - 2026-11-21

### Changed

- chore: bump actions/setup-go from 7.0.0 to 7.1.0 in the actions-minor-and-patch group (#523)

## [1.18.101] - 2026-11-20

### Changed

- chore: bump golang from 1.27.3-alpine to 1.27.4-alpine in /backend/api-service in the docker-minor-and-patch group across 1 directory (#518)

## [1.18.100] - 2026-11-19

### Changed

- The merging guide notes that GitHub's default-setup CodeQL scan still runs on the
  `chore(release): v<x.y.z> [skip ci]` stamp commit, because `[skip ci]` does not suppress it, so
  that run is expected rather than a sign the skip failed.

## [1.18.99] - 2026-11-19

### Changed

- The changelog scheme moves from `per-merge` to `stamp-on-tag` (ADR 0027, superseding ADR 0009
  and part of ADR 0005). A branch no longer predicts the version its merge will mint: `/ship`
  writes its entries to its own `changelog.d/<branch-slug>.md` fragment and never edits
  `CHANGELOG.md`. After each merge to `main`, `version.yml` runs the new
  `scripts/stamp-changelog.mjs`, which turns every untagged merge's fragments (or, with none, its
  PR title) into a dated section with its compare link, pushes one
  `chore(release): v<x.y.z> [skip ci]` commit through the release GitHub App the main ruleset
  lets bypass it, tags each merge commit, and creates its GitHub Release from that section. Open
  PRs now merge in any order without renumbering, and Dependabot merges get a section without a
  backfill.
- The `Changelog Version` check keeps its required name but now verifies the branch's fragments
  and fails when a branch edits a released section, a `## [Unreleased]` entry or a fragment
  already on `main`. Dependabot PRs pass it without the old author exemption.
- The shared `ship`, `docs-updater` and `end-session` skills are reinstalled from
  `jwh3times/skills` with `stamp-on-tag` support, the canonical `check-changelog.mjs` is updated,
  and `skills-lock.json` now records the source commit of every installed skill.

## [1.18.98] - 2026-11-18

### Security

- The committed Claude Code permission allowlist (`.claude/settings.json`) no
  longer lets an agent run arbitrary code without asking. Wildcard rules for
  `npm run`, `npm test`, `npm install`, `go run`, `go test`, `go build`,
  `go vet`, `docker compose` and `docker-compose` are replaced by the exact
  check, test, build and stack commands `AGENTS.md` and CI document: the repo
  policy and agent-config checks, the frontend type-check, lint, format check,
  build, unit and browser tests, `npm ci`, the pinned Staticcheck run,
  whole-module Go test, vet and build, and the documented Compose start, stop
  and status forms. Commands that write files, delete volumes, or run inside a
  container now prompt. Read-only rules are added for `git fetch`,
  `git merge-base`, `gh project item-list` and `field-list`,
  `npx prettier --check`, `docker compose ps` and `logs`, and the Context7
  documentation tools. No application behavior changes.

## [1.18.97] - 2026-11-18

### Changed

- The agent operating guides now carry the lessons that previously lived only
  in one agent's private memory, so every agent and machine reads the same
  rules. Three new guides in `docs/agents/` cover what happens after a PR opens
  (`merging.md`: whether CI's answer is for your commit, reds that aren't the
  code, merging, and Dependabot's red-on-arrival bumps), how to prove a card's
  premise, a test or a gate (`verification.md`), and the development machine's
  traps (`local-runs.md`). `dev-flow.md` gains what to do before implementing,
  `issue-tracker.md` the ways `gh project` answers quietly wrong and the check
  for cleared external blockers, `human-follow-up.md` the wiki archive rule, and
  the `go-services` agent notes the typed-nil hazard of an interface parameter
  and Bungie data facts verified by capture. `AGENTS.md` and the docs map index
  the new guides. No application behavior changes.

## [1.18.96] - 2026-11-16

### Fixed

- The agent issue-tracker guide's "Read an issue" command
  (`docs/agents/issue-tracker.md`) no longer fails: `gh` rejects `--comments`
  together with `--json`, so the guide now reads comments through the
  `comments` JSON field, and its "fetch the relevant ticket" section no longer
  gives a second, different command.

## [1.18.95] - 2026-11-16

### Changed

- Collections and Records now share one implementation of request coalescing.
  Concurrent cache misses for the same membership still join a single Bungie
  read, with the same three-minute bound, independent per-caller cancellation,
  and no caching of work every caller abandoned. The protocol now lives once in
  `services/sharedread` instead of twice, so a lifetime fix is made and tested
  in one place. No API or user-visible behavior changes (#506).

## [1.18.94] - 2026-11-16

### Fixed

- A roll-target match for an any-weapon target no longer shows up as if it were
  tied to one weapon. In the item drawer, its badge lost the "Any weapon:"
  prefix for as long as the saved-target list was loading or had failed. On the
  Roll targets page, its card took the matched copy's weapon name instead of
  "Any weapon with …" in the moment after a target was deleted or an import
  refetched. Each match in `GET /api/rolltargets/matches` now carries
  `anyWeapon`, so both views label it from the match itself rather than
  guessing when the separately loaded list lacks the target (#505).

## [1.18.93] - 2026-11-16

### Changed

- Bumped Node from 26.13.0 to 26.13.1 in `.nvmrc` and the three frontend
  Dockerfiles, and re-pinned the Playwright browser image digest to match
  (Dependabot, #503).

## [1.18.92] - 2026-11-16

### Changed

- Refreshed the digest of the `postgres:18.6-alpine3.24` image used by the
  three Docker Compose PostgreSQL services; the tag is unchanged (Dependabot,
  #501).

## [1.18.91] - 2026-11-16

### Changed

- Bumped `github.com/jackc/pgx/v5` from 5.12.0 to 5.13.0 in
  `backend/api-service/` (Dependabot, #502).

## [1.18.90] - 2026-11-16

### Changed

- Bumped `@testing-library/user-event` from 14.6.9 to 14.6.10, `jsdom` from
  31.0.0 to 31.0.1, `oxlint-tsgolint` from 7.0.2006 to 7.0.2007, `prettier`
  from 3.9.10 to 3.10.1, and `vite` from 8.3.7 to 8.3.8 in `frontend/`
  (Dependabot, #504).

## [1.18.89] - 2026-11-13

### Changed

- Bumped `@testing-library/user-event` from 14.6.8 to 14.6.9, `oxlint` from
  1.92.0 to 1.93.0, and `vite` from 8.3.6 to 8.3.7 in `frontend/`, with
  transitive lockfile updates (Dependabot, #500).

## [1.18.88] - 2026-11-13

### Removed

- The Vitest setup no longer turns HTTP keep-alive off through undici's global
  dispatcher, and `undici` is no longer a direct frontend devDependency.
  `@mswjs/interceptors` 0.45.12 fixes the socket-reuse bug
  (mswjs/interceptors#862) that it worked around. `msw` moves to 3.0.5. The
  app itself is unchanged.

### Fixed

- Three frontend tests that the workaround had kept green by changing timer
  order now wait for the outcome they check. "rolls back a failed bulk delete"
  had never seen the optimistic removal render, so it passed without testing
  the rollback. It now holds the failing request until the removal shows, and
  holds the follow-up refetch until the item is back, so a broken rollback
  fails it. "keeps selection on a failed bulk action" waits for the failure
  toast. The Collections deep-link test waits for a perk instead of the
  section title, which also shows while perks load. Mutation checks confirmed
  each WishList test fails when the code it guards breaks, and a delayed perks
  response reproduced the Collections failure before the fix.

## [1.18.87] - 2026-11-12

### Changed

- `/what-next` puts an active handoff first: when `handoff_map.json` names one
  for this repository, the report leads with it and recommends `/lets-go`, and
  one whose document has not reached this machine is shown as pending. It still
  changes nothing, and a machine without the handoffs config skips the check.

## [1.18.86] - 2026-11-12

### Added

- `/what-next`, a shared skill from `jwh3times/skills`, reports what to work on
  next. It reads the open issues, open PRs and the board, and ranks the work by
  the board's `Priority` and then its manual order, per the new
  `Priority order` setting in `docs/agents/issue-tracker.md`. It names one
  item and the command that takes it, and changes nothing on GitHub. The
  development flow's routing points at it when nothing is chosen yet.

## [1.18.85] - 2026-11-12

### Changed

- Bumped `@vitejs/plugin-react` from 6.2.1 to 6.3.0 in `frontend/`
  (Dependabot, #496).

## [1.18.84] - 2026-11-12

### Changed

- Bumped the `alpine` base image of `backend/api-service/Dockerfile` from
  3.24.3 to 3.24.4 (Dependabot, #495).

## [1.18.83] - 2026-11-12

### Added

- Contributors and agents share one set of MCP servers, committed for Claude
  Code (`.mcp.json`) and Codex (`.codex/config.toml`): Context7 for current
  library and framework documentation, and a pinned Playwright MCP server that
  drives the running app in bundled Chromium with an isolated profile.
  `AGENTS.md` has a new MCP servers section. It covers enabling the servers in
  each tool, the one-time browser install Playwright MCP needs, and bumping its
  pin by hand, since Dependabot reads neither file. The server's
  `.playwright-mcp/` output folder is ignored. No application behavior changes.

## [1.18.82] - 2026-11-12

### Security

- The Go toolchain pin moved from 1.26.10 to 1.26.11 everywhere it is declared:
  `go.mod`, both workflows' `GO_VERSION`, and the documented Staticcheck
  command. It clears GO-2026-6859, a `net/http` race in which an HTTP/1 server
  whose handler reads a `MaxBytesReader`-limited body while writing response
  headers can crash. `govulncheck` traced it through the API's handlers and
  Bungie client.

## [1.18.81] - 2026-11-10

### Changed

- Bumped `@tanstack/react-query` from 5.106.1 to 5.107.1,
  `@tailwindcss/postcss` and `tailwindcss` from 4.3.4 to 4.3.5, and `oxlint`
  from 1.91.0 to 1.92.0 in `frontend/` (Dependabot, #488).

## [1.18.80] - 2026-11-10

### Changed

- The installed-skills check (`scripts/check-skills.mjs`) reads the version 2
  `skills-lock.json` that `skills` CLI 1.8.0 writes, whose hashes no longer
  depend on line endings, so the shared skills install with the current CLI
  instead of a pinned 1.7.4 (#491). The lock is now version 2; no skill's
  content changed. No behavior changes.

## [1.18.79] - 2026-11-10

### Changed

- The roadmap's Production Deployment Path now lists widening the `god-roll`
  feature flag beyond the alpha tier among the items that wait on the
  public-deployment decision (#468), alongside notifications, shareable
  progress and metrics. No behavior changes.

## [1.18.78] - 2026-11-10

### Changed

- The roadmap now records the owner's decisions on roll targets' follow-on
  scope (#471):
  - The mockup's "Best farm: {source}" line is dropped. The item drawer
    already lists every acquisition source.
  - Saving a roll target without a DIM import stays deferred.
  - The `god-roll` feature flag stays alpha-only until public deployment is
    decided (#468).

  No behavior changes.

## [1.18.77] - 2026-11-09

### Fixed

- The Docker agent guide no longer says the Node version policy test keeps image
  digests aligned. The test compares Node versions and image tags only and
  accepts any well-formed digest, so a digest-only `node` bump from Dependabot
  passed every check while `frontend/Dockerfile.playwright` kept the old
  digest. The guide, `SETUP.md`, `frontend/README.md` and `AGENTS.md` now name
  `npm run sync:image-pins -- --check` as the digest check to run on every
  Dependabot `node` bump, green or not.

## [1.18.76] - 2026-11-09

### Fixed

- Browsing any signed-in page now keeps a visit open for the since-last-visit
  digest. Before, only the Dashboard recorded activity, so a player who stayed
  on Collections, Roll targets or This Week for more than two hours got a new
  "since your last visit" digest on their next Dashboard view without having
  left. The app now records activity when a page loads, on each route change
  and when the window regains focus, at most once every five minutes. A real
  gap of more than two hours still starts a new visit, now on whichever page
  the player opens first, as ADR 0023 specifies. This removes the matching
  Known Limitations entry.

## [1.18.75] - 2026-11-09

### Changed

- Frontend dependencies move to `@tanstack/react-query` 5.106.1,
  `@tanstack/react-virtual` 3.14.26, `@playwright/test` 1.65.0, `oxlint`
  1.91.0, `oxlint-tsgolint` 7.0.2006 and `vite` 8.3.6 (Dependabot, finished by
  hand).
- The Playwright browser-test image is re-pinned to `v1.65.0-noble` to match
  the new `@playwright/test`. Dependabot's npm update leaves that Docker pin
  behind, so the visual suite could not launch its browser.
- The Dashboard and Guardian visual baselines are regenerated. Playwright
  1.65's Chromium draws the small monospace labels a few pixels narrower,
  about 1% of each page; layout and headings are unchanged, and the other
  eight baselines still match.
- The changelog now records the releases v1.18.70 to v1.18.74, which merged
  without entries.

## [1.18.74] - 2026-11-09

### Changed

- The frontend `node` 26.13.0 images are re-pinned to current digests: the
  Alpine image in `frontend/Dockerfile` and `frontend/Dockerfile.dev`
  (Dependabot), and the Debian slim image in `frontend/Dockerfile.playwright`,
  which Dependabot does not manage (by hand, with `npm run sync:image-pins`).

## [1.18.73] - 2026-11-09

### Changed

- Bumped `jsdom`, the Vitest test environment, from 30.1.3 to 31.0.0 in
  `frontend/` (Dependabot). Its breaking changes are a new canvas backend,
  which the frontend does not use, and a new CSS engine; the unit tests pass
  unchanged. The lockfile drops the transitive packages of the old CSS
  implementation.

## [1.18.72] - 2026-11-09

### Changed

- Bumped `github.com/mattn/go-sqlite3` from 1.14.52 to 1.14.53 in
  `backend/api-service/` (Dependabot).

## [1.18.71] - 2026-11-09

### Changed

- The `golang` builder image in `backend/api-service/Dockerfile` is re-pinned
  to a current digest of the same tag (Dependabot).

## [1.18.70] - 2026-11-09

### Changed

- The `postgres:18.6-alpine3.24` image used by the three Compose PostgreSQL
  services is re-pinned to a current digest of the same tag (Dependabot).

## [1.18.69] - 2026-11-09

### Changed

- `AGENTS.md` now says, in its Minikube setup section, that `k8s/startup.ps1`
  needs a Docker-runtime profile: it creates new clusters with
  `--container-runtime=docker` and stops before building when an existing
  profile uses another runtime or `minikube docker-env` fails. Agents that read
  only `AGENTS.md` previously had no explanation for the startup script
  refusing a cluster made by a plain `minikube start`.

## [1.18.68] - 2026-11-08

### Fixed

- The Minikube startup script (`k8s/startup.ps1`) works again from a clean
  state. Minikube v1.39 creates new clusters with the containerd runtime, where
  `minikube docker-env` fails on Windows. The script ignored that failure and
  built both images into the host's Docker daemon, so the pods could never
  start. It now:
  - starts the cluster with `--container-runtime=docker`;
  - stops with instructions when an existing profile uses another runtime,
    and never deletes a profile itself;
  - stops before any build when `minikube docker-env` fails;
  - retries a failed image build once, 15 seconds later, when it has just
    started the cluster. For about 10 seconds after a cluster starts, build
    steps cannot resolve hostnames, so the first package fetch failed every
    time.
- `k8s/README.md` now shows the runtime flag and both port-forwards, frontend
  on 5273 and API on 8081, and gains a troubleshooting entry for the wrong
  runtime.

### Changed

- New fake-CLI tests run the startup script's cluster start-up against fake
  `minikube`, `docker` and `kubectl`, since no CI job runs Minikube. They run
  in `npm run test:policy` and in the Windows portability job under both
  Windows PowerShell 5.1 and PowerShell 7.

## [1.18.67] - 2026-11-06

### Changed

- Frontend unit tests move from MSW 2 to MSW 3 (`msw` 3.0.4). Handlers import
  from `msw/http` and `msw/utils/delay`, every test runs inside its own server
  boundary, and an unhandled request still fails the test. Because an MSW 3
  handler in Node sees a request rebuilt from the socket, tests that check
  cancellation or credentials now read what the app passed to `fetch` through
  the `observeSentRequests` test helper. Mutation checks confirmed each
  rewritten test still fails when the abort or credentials code it guards
  breaks.
- The Vitest setup turns HTTP keep-alive off through undici's global
  dispatcher, and `undici` is now a direct frontend devDependency. This works
  around an MSW interceptor bug (mswjs/interceptors#862) that let a request
  on a reused socket reach the real network and fail order-dependent tests.
  Removing it once upstream fixes the bug is tracked in #473. The app itself
  is unchanged.

## [1.18.66] - 2026-11-06

### Changed

- Bumped `@tanstack/react-query` from 5.105.1 to 5.105.3,
  `@tailwindcss/postcss` and `tailwindcss` from 4.3.3 to 4.3.4, and `vitest`
  and `@vitest/coverage-v8` from 5.0.5 to 5.1.0 in `frontend/` (Dependabot,
  #463).

## [1.18.65] - 2026-11-06

### Changed

- Board guidance: every open board item is now an issue; the board holds no
  draft items (ADR 0026, superseding ADR 0024's draft rule in part). Readiness
  stays the triage label, and committing to work through `/to-spec`,
  `/to-tickets` or `/wayfinder` is still what makes it `ready-for-agent`.
- A new `blocked` label sits beside the triage label on any issue that waits on
  something outside itself, and a new board `Priority` field (`P1 — Next`
  through `P4 — Parked`) orders every open item, blocked or not. The ready
  frontier is the open `ready-for-agent` issues without `blocked`, with no open
  native blocker and no assignee, in priority order.
- Issue forms now apply `needs-triage` alongside `bug` or `enhancement`, so a
  new report starts in triage.
- ROADMAP.md links each backlog item to its tracking issue and lists the
  `god-roll` flag tier as an open roll-targets decision. ADR 0023 and the known
  limitations note that the digest visit clock advances only on Dashboard
  views, not every page load as the ADR specifies; the fix is tracked in #470.

## [1.18.64] - 2026-11-05

### Changed

- Bumped `@tanstack/react-query` from 5.105.0 to 5.105.1,
  `@tanstack/react-virtual` from 3.14.24 to 3.14.25, and `@vitejs/plugin-react`
  from 6.1.2 to 6.2.1 in `frontend/` (Dependabot).

## [1.18.63] - 2026-11-04

### Changed

- Board guidance: once a draft becomes an issue, a blocker that is another
  issue is recorded only as a native `blocked_by` edge, and the `Blocked By`
  field holds only what blocks it from outside the project.

## [1.18.62] - 2026-11-03

### Changed

- Frontend tooling moves from Node 26.12.1 to 26.13.0 everywhere it is pinned:
  `.nvmrc`, which CI reads, and all three frontend Dockerfiles. The
  Playwright browser-test image is re-pinned to the current digest of its
  republished `v1.64.1-noble` tag (Dependabot, finished by hand).
- The changelog now records the Dependabot release v1.18.61, which merged
  without an entry.

## [1.18.61] - 2026-11-03

### Changed

- Bumped `github.com/jackc/pgx/v5` from 5.11.0 to 5.12.0 in
  `backend/api-service/`, with its transitive `github.com/jackc/puddle/v2`
  moving from 2.2.2 to 2.2.3 (Dependabot).

## [1.18.60] - 2026-11-02

### Changed

- `end-session` now closes every session with the same report: what it did,
  the docs it searched and updated, open PRs and security alert counts, and
  the human steps owed before the next session.
- The changelog now records the Dependabot releases v1.18.58 and v1.18.59,
  which merged without an entry.

## [1.18.59] - 2026-11-02

### Changed

- Bumped the `dpage/pgadmin4` image in `docker-compose.yml` from 9.17 to 9.19
  (Dependabot).

## [1.18.58] - 2026-11-02

### Changed

- Bumped `@tanstack/react-virtual` from 3.14.23 to 3.14.24, `react-router`
  from 8.5.0 to 8.5.1 and `@types/node` from 26.6.5 to 26.6.6 in `frontend/`
  (Dependabot).

## [1.18.57] - 2026-11-01

### Added

- `THIRD_PARTY_NOTICES.md` carries the MIT license notice of the installed
  `mattpocock/skills` skills, which install without it.

## [1.18.56] - 2026-11-01

### Changed

- Every `mattpocock/skills` skill now installs from one snapshot pinned by
  commit, the same in every repository that shares `jwh3times/skills`, and
  `resolving-merge-conflicts` is gone. `scripts/check-skills.mjs` fails CI
  when an installed skill differs from `skills-lock.json`, and the rules local
  edits carried moved to `AGENTS.md` or `docs/agents/`.

## [1.18.55] - 2026-10-31

### Changed

- The development flow and shared-skills text in `AGENTS.md` now come from
  `jwh3times/skills`: `scripts/sync-agents.mjs` writes them between marked
  lines, and its check fails when they drift. `docs/agents/dev-flow.md` and
  `docs/agents/triage-labels.md` hold only what this repository adds to the
  shared defaults, and the shared skills are refreshed to match.

## [1.18.54] - 2026-10-31

### Changed

- The version, changelog, docs and sync scripts are now the canonical ones
  from `jwh3times/skills`, and the shared skills are refreshed to match.
  **Changelog Version** also requires a section for every released build
  outside the archived lines. **Format Check** now runs
  `node scripts/check-docs.mjs`, which replaces the documentation links test
  and also requires the doc map to list every document.
- The changelog now records the Dependabot releases v1.18.52 and v1.18.53,
  which merged without an entry.

## [1.18.53] - 2026-10-30

### Changed

- Bumped `@tanstack/react-query` from 5.104.5 to 5.105.0,
  `@tanstack/react-virtual` from 3.14.22 to 3.14.23, `oxlint` from 1.89.0 to
  1.90.0 and `postcss` from 8.5.31 to 8.5.32 in `frontend/` (Dependabot).

## [1.18.52] - 2026-10-30

### Changed

- Refreshed the pinned `golang` image digest in
  `backend/api-service/Dockerfile` from `b8c9b82` to `d200d2d` (Dependabot).

## [1.18.51] - 2026-10-30

### Changed

- The doc map in `docs/agents/docs.md` now covers `CONTEXT.md` (`frozen`),
  `VERSION` (`ship-owned`) and the design and icon notes under
  `frontend/design/`, so `/docs-updater` audits them too. `/end-session`
  handles worktrees and scratch files through its own rules rather than
  cleanup-list entries.

## [1.18.50] - 2026-10-30

### Changed

- The shared agent skills are refreshed from `jwh3times/skills`, which now give
  most settings a default, so the ones that matched leave `docs/agents/`.
  `/end-session` runs the generated-config check every time, not only when
  agent sources changed. `/handoff` names `npm run bootstrap:private` for a
  machine without `private/`, and `/lets-go` offers it.

## [1.18.49] - 2026-10-30

### Changed

- The shared agent skills are refreshed from `jwh3times/skills`. Agents commit
  in `private/` only after asking, by one procedure every repository shares,
  which also confirms the companion is private before pushing;
  `docs/agents/workspace.md` keeps only this repository's own check, under
  `Companion commit checks`. `/ship` reports an open PR that claims the same
  version again, and `/lets-go` installs from a changed lockfile.
- The changelog now records the Dependabot release v1.18.48, which merged
  without an entry.

## [1.18.48] - 2026-10-29

### Changed

- Refreshed the pinned `postgres:18.6-alpine3.24` image digest in
  `docker-compose.yml` (Dependabot). No application behavior changed.

## [1.18.47] - 2026-10-28

### Changed

- The shared agent skills are refreshed from `jwh3times/skills`: code spans
  that broke across a line in the skills and their settings now stay on one
  line. No behavior changes.

## [1.18.46] - 2026-10-28

### Changed

- The shared agent skills are refreshed from `jwh3times/skills`. A repository
  setting with a shared default (the release commit message, the empty
  `Unreleased` line) is now written in `docs/agents/` only to override it, so
  `docs/agents/releases.md` drops the two that matched.
- `/ship` now runs the frontend Vitest suite among its fast checks when
  `frontend/` changed, so a failing unit test is caught before the push instead
  of in **Test Frontend**.
- `npm run lint:agents` names the checkout it linted, and
  `node scripts/lint-agent-neutrality.mjs <root>` lints another checkout.

## [1.18.45] - 2026-10-27

### Changed

- The `ship`, `end-session`, `handoff` and `lets-go` agent skills now install
  from the shared `jwh3times/skills` repository instead of being maintained
  here, and the `docs-updater` subagent becomes a skill installed the same way
  (ADR 0025). What the skills need to know about this repository lives in
  settings files under `docs/agents/`, which each skill proposes on its first
  run; `docs/agents/human-followups.md` becomes the `human-follow-up.md`
  settings file, and the follow-up procedure ships with the skills.
  `/end-session` keeps newly discovered work that nobody has committed to as a
  project draft item, as ADR 0024 decides.
- `/handoff` and `/lets-go` read how the Handoffs folder reaches each machine
  from that machine's `~/.config/handoffs/config`, proposed on their first run.
- The required Format Check now also runs `npm run lint:agents`, which rejects
  agent and skill sources that would read wrongly from their mirrored copies,
  and runs the repository policy tests through the new `npm run test:policy`.

## [1.18.44] - 2026-10-26

### Changed

- The engineering skill flow is now the binding development process for coding
  agents. Every code change starts from a ready issue — a `ready-for-agent`
  spec, ticket, or triage brief, or a `bug` issue worked through
  `/diagnosing-bugs` — and an agent with none routes the user to the next
  command instead of editing. `AGENTS.md` states the gate and
  `docs/agents/dev-flow.md` holds the routing, what counts as code, the
  exemptions (dependency bumps, docs and agent config, release prep, and an
  explicit user waiver), and the issue-linking rules.
- Branches for issue work are named `<type>/<issue#>-<slug>`, and the PR body
  opens with `Closes #N` or `Part of #N`. `/ship` now writes that line first and
  keeps it when refreshing a PR; `CONTRIBUTING.md` documents both.
- ADR 0024 supersedes ADR 0022's draft rule in part: running `/to-spec`,
  `/to-tickets`, or `/wayfinder` commits to work and creates its issue, so only
  uncommitted work stays a project draft item.
- The changelog now records the Dependabot releases v1.18.42 and v1.18.43,
  which merged without entries.

## [1.18.43] - 2026-10-26

### Changed

- Updated the API image's `golang` build stage 1.27.2 → 1.27.3 and `alpine`
  runtime 3.24.2 → 3.24.3, and the frontend Node tooling 26.12.0 → 26.12.1
  across `.nvmrc` and all three frontend Dockerfiles, with a refreshed
  Playwright `v1.64.1-noble` image digest (Dependabot, with the pin sync). No
  application behavior changed.

## [1.18.42] - 2026-10-26

### Changed

- Updated `@tanstack/react-virtual` 3.14.21 → 3.14.22, `oxlint-tsgolint`
  7.0.2004 → 7.0.2005, and `vite` 8.3.4 → 8.3.5 (Dependabot). No application
  behavior changed.

## [1.18.41] - 2026-10-25

### Fixed

- The Windows workspace-portability suite no longer fails intermittently with
  `EPERM` while removing its temporary fixtures. The fake `op.exe` fixture is a
  copy of `node.exe`, and Windows can keep a just-exited executable locked
  briefly, so each test's immediate cleanup now retries with `rmSync`'s built-in
  backoff. No application or script behavior changed.

### Changed

- The changelog now records the Dependabot release v1.18.40, which merged
  without an entry.

## [1.18.40] - 2026-10-25

### Changed

- Updated `@tanstack/react-query` 5.104.4 → 5.104.5, `react-router` 8.4.0 →
  8.5.0, and `oxlint` 1.88.0 → 1.89.0 (Dependabot). No application behavior
  changed.

## [1.18.39] - 2026-10-22

### Changed

- The frontend's type-aware oxlint run now reports zero warnings, down from 75.
  Most were corrected in code rather than silenced: react-router `navigate()`
  promises are explicitly discarded, assertions the compiler already satisfied
  are gone, Vitest mocks and Playwright helper values are typed, and test
  callbacks with nothing to await are no longer `async`. Exported hooks and
  helpers in component files, `CategoryTree`'s intended prop-to-state sync, and
  the React Compiler notice on `useVirtualizer` keep the existing
  `oxlint-disable-next-line` convention. No application behavior changed.
- The changelog now records the four Dependabot releases v1.18.35 through
  v1.18.38, which merged without entries.

## [1.18.38] - 2026-10-22

### Changed

- Updated `@tanstack/react-query` 5.104.3 → 5.104.4, `@tanstack/react-virtual`
  3.14.20 → 3.14.21, and `postcss` 8.5.30 → 8.5.31 (Dependabot). The new
  `@tanstack/virtual-core` 3.19.6 measures the scroll container with
  `clientHeight` instead of `offsetHeight`, so the jsdom stubs in the cosmetics
  tests moved with it. No application behavior changed.

## [1.18.37] - 2026-10-22

### Changed

- The production frontend image's `nginxinc/nginx-unprivileged` base moved from
  1.31.6-alpine3.24 to 1.31.7-alpine3.24 (Dependabot).

## [1.18.36] - 2026-10-20

### Changed

- Frontend tooling moved from Node.js 26.11.1 to 26.12.0 in `.nvmrc` and all
  three frontend Dockerfiles (Dependabot).

## [1.18.35] - 2026-10-20

### Changed

- Updated frontend dependencies (Dependabot): `react` and `react-dom` 19.3.0 →
  19.3.1, `@tanstack/react-query` 5.104.2 → 5.104.3, `@tanstack/react-virtual`
  3.14.17 → 3.14.20, `@playwright/test` 1.64.0 → 1.64.1 (with the matching
  Playwright image pin), `@axe-core/playwright` 4.13.0 → 4.14.0,
  `@vitest/coverage-v8` 5.0.4 → 5.0.5, `jsdom` 30.1.2 → 30.1.3, and `oxlint`
  1.87.0 → 1.88.0.

### Fixed

- The data-freshness chip's refresh button now includes its visible label in its
  accessible name (WCAG 2.5.3), which axe-core 4.14.0 began flagging.

## [1.18.34] - 2026-10-20

### Security

- The Go toolchain pin moved from 1.26.9 to 1.26.10 everywhere it is declared —
  `go.mod`, both workflows' `GO_VERSION`, and the documented Staticcheck
  command. It clears GO-2026-6809, which distrusts compromised intermediate
  certificates in `crypto/x509` and which `govulncheck` traced from the API's
  bounded response reader into `x509.Certificate.Verify`.

### Changed

- The changelog now records the five Dependabot releases v1.18.29 through
  v1.18.33, which merged without entries.

## [1.18.33] - 2026-10-18

### Changed

- Updated five frontend development dependencies (Dependabot):
  `@tanstack/react-virtual` 3.14.15 → 3.14.17, `@testing-library/user-event`
  14.6.7 → 14.6.8, `@vitest/coverage-v8` 5.0.3 → 5.0.4, `postcss` 8.5.29 →
  8.5.30, and `vitest` 5.0.3 → 5.0.4. No application behavior changed.

## [1.18.32] - 2026-10-15

### Changed

- Updated `@tanstack/react-query` from 5.104.1 to 5.104.2 (Dependabot).

## [1.18.31] - 2026-10-15

### Changed

- Refreshed the pinned `nginxinc/nginx-unprivileged:1.31.6-alpine3.24`
  production-image digest.

## [1.18.30] - 2026-10-14

### Changed

- The API image's `golang` builder moved from 1.27.1-alpine to 1.27.2-alpine
  (Dependabot).

## [1.18.29] - 2026-10-14

### Changed

- Updated three frontend dependencies (Dependabot): `@tanstack/react-virtual`
  3.14.14 → 3.14.15, `oxlint-tsgolint` 7.0.2003 → 7.0.2004, and `prettier`
  3.9.9 → 3.9.10. No application behavior changed.

## [1.18.28] - 2026-10-13

### Changed

- The per-IP rate limiter on the sign-in endpoints now includes
  `"code": "RATE_LIMITED"` in its 429 response, matching the API's other error
  responses.
- Documentation follow-ups from the audit: the Go subagent definition lists the
  login-failure and Bungie reconnect audit events, ADRs 0002 and 0006 note that
  the access JWT no longer carries a role claim, and the icon-pack README says
  its assets live in `frontend/public/`.

## [1.18.27] - 2026-10-13

### Fixed

- A Bungie HTTP 429 whose `Retry-After` names more than 10 seconds is now
  reported as rate limited immediately instead of holding the request open for
  the full wait. The 10-second limit previously applied only to throttles
  reported inside a normal response.
- The Minikube startup script now forwards the API to `localhost:8081` alongside
  the frontend. The browser calls the API at that address, so a Minikube
  deployment previously loaded the page but could not reach the API.

### Changed

- Corrected the public documentation against the code after a full audit. The
  contributor guide now lists `Browser E2E + Axe` as a required check; the
  security and architecture docs no longer describe a role hint in the JWT and
  now cover the inbound auth rate limiter, the request-body cap, digest
  ownership checks, and previously unlisted routes and feature-flag gates; the
  setup guide documents `CACHE_TTL_RECORDS` and `DB_MAX_CONNS` and which
  settings Compose does not pass through.
- ADR 0015 is marked implemented in `v1.3.31`, ADR statuses follow one
  vocabulary, and ADRs describing since-changed code carry dated update notes.
- The agent operating guide and subagent definitions match the current schema,
  store and route names, error codes, lint rules, and frontend data modules.
- Corrected four earlier changelog entries: the `golang.org/x/mod` versions in
  1.18.17, a wish-list claim in 1.3.25 that shipped in 1.3.31, and the dates of
  1.3.58 and 1.3.9.

## [1.18.26] - 2026-10-13

### Changed

- Removed the agent guide's instruction to hold `actions/setup-node` at v7.0.0.
  The hold waited on a patched `brace-expansion` (GHSA-3jxr-9vmj-r5cp, upstream
  issue 1596), which v7.1.0 ships and v1.18.22 adopted.

## [1.18.25] - 2026-10-13

### Changed

- The changelog now records the three Dependabot releases v1.18.22 through
  v1.18.24, which merged without entries.

## [1.18.24] - 2026-10-13

### Changed

- Updated `@tanstack/react-virtual` from 3.14.13 to 3.14.14, `@types/node` from
  26.6.4 to 26.6.5, Vite from 8.3.2 to 8.3.4, and `@playwright/test` from 1.63.0
  to 1.64.0. The pinned Playwright browser image moved to `v1.64.0-noble` with
  it.

## [1.18.23] - 2026-10-13

### Changed

- Frontend Node tooling moved from 26.10.0 to 26.11.1: `.nvmrc`, which CI reads,
  and the Node pins in all three frontend Dockerfiles.

## [1.18.22] - 2026-10-13

### Changed

- Updated the pinned `actions/setup-node` workflow action from v7.0.0 to v7.1.0
  and `actions/upload-artifact` from v7.0.1 to v7.0.2.

## [1.18.21] - 2026-10-13

### Security

- The Go toolchain pin moved from 1.26.6 to 1.26.9 everywhere it is declared —
  `go.mod`, both workflows' `GO_VERSION`, and the documented Staticcheck
  command — and the API's indirect `golang.org/x/net` dependency moved from
  0.58.0 to 0.60.0. Together they clear nine advisories `govulncheck` traced
  from API code into `net/http`, `net/textproto`, `crypto/tls`, and
  `x/net/http2`: GO-2026-6603, GO-2026-6605, GO-2026-6607, GO-2026-6608,
  GO-2026-6610, GO-2026-6611, GO-2026-6612, GO-2026-6613, and GO-2026-6617.
  The indirect `golang.org/x/crypto` (0.55.0 to 0.57.0) and `golang.org/x/sys`
  (0.47.0 to 0.48.0) modules moved with it.

## [1.18.20] - 2026-10-08

### Changed

- Refreshed the pinned `nginxinc/nginx-unprivileged:1.31.6-alpine3.24`
  production-image digest.

## [1.18.19] - 2026-10-08

### Changed

- Updated `@vitejs/plugin-react` from 6.1.1 to 6.1.2, jsdom from 30.1.1 to
  30.1.2, oxlint from 1.86.0 to 1.87.0, and PostCSS from 8.5.28 to 8.5.29.

## [1.18.18] - 2026-10-08

### Changed

- Updated the transitive `source-map-js` dependency from 1.2.1 to 1.2.2.

## [1.18.17] - 2026-10-08

### Security

- Updated the API's indirect `golang.org/x/text` dependency from 0.40.0 to 0.42.0
  to clear GO-2026-6629, a panic on crafted input in `x/text/secure/precis` that
  `govulncheck` traced from the PostgreSQL connection pool setup. The other
  indirect `golang.org/x` modules moved forward with it: `mod` from 0.38.0 to
  0.41.0, and `crypto`, `net`, `sync`, `tools`, and `telemetry` by one release
  each.

## [1.18.16] - 2026-10-07

### Changed

- Updated `@tanstack/react-query` from 5.104.0 to 5.104.1.

## [1.18.15] - 2026-10-05

### Changed

- Updated `@types/node` from 26.6.3 to 26.6.4, `@vitest/coverage-v8` and Vitest
  from 5.0.2 to 5.0.3, and Vite from 8.3.1 to 8.3.2.

## [1.18.14] - 2026-10-02

### Changed

- Updated oxlint from 1.85.0 to 1.86.0.

## [1.18.13] - 2026-10-01

### Changed

- Refreshed the pinned `nginxinc/nginx-unprivileged:1.31.6-alpine3.24`
  production-image digest.

## [1.18.12] - 2026-09-29

### Changed

- Updated `@tanstack/react-query` from 5.103.2 to 5.104.0 and `@types/node` from
  26.6.2 to 26.6.3.

## [1.18.11] - 2026-09-29

### Fixed

- Retry Bungie throttles reported inside a normal response. Every throttle code
  Bungie defines (31, 35–37, 51, 54–57) is now retried within the existing retry
  budget, waiting the `ThrottleSeconds` Bungie names, or 1s, 2s, 3s when it names
  zero. A requested wait longer than 10 seconds is returned instead of held open.
- Report Bungie rate limiting consistently as HTTP 429 `RATE_LIMITED`. Previously
  only throttle code 36 did; the other throttle codes returned 502 `BUNGIE_ERROR`,
  and an HTTP 429 that outlasted the retry budget returned 500 `INTERNAL_ERROR`,
  including on roll-target matches.
- The Bungie client no longer waits after its final retry attempt.

## [1.18.10] - 2026-09-29

### Fixed

- Record API requests abandoned by their client as cancellations rather than server
  faults. When a browser aborts a superseded read or disconnects, the API now logs
  the request as status 499 at info and writes no error-level log line; before, it
  answered with a 500 internal error and logged an error. Search, Guardian,
  Collections, and roll-target-match cancellation made this routine. A server
  deadline, or a real failure that coincides with a disconnect, is still reported
  as a failure.

## [1.18.9] - 2026-09-29

### Changed

- Cancel unused Collections and roll-target match requests. A membership refresh
  that supersedes an unfinished reload, or leaving the page before it loads, now
  stops the earlier request instead of leaving it running on the server beside its
  replacement. Repeated refreshes no longer stack Collections analysis or
  owned-inventory reads, and other consumers of the same data keep their shared
  request.

## [1.18.8] - 2026-09-28

### Changed

- Updated Node.js 26.9.0 → 26.10.0 for frontend tooling: `.nvmrc`, both frontend
  Dockerfiles, and the Playwright image build (Dependabot, completed by hand).
  No application behavior changed.

## [1.18.7] - 2026-09-28

### Changed

- Updated five frontend development dependencies (Dependabot):
  `@vitest/coverage-v8` 5.0.1 → 5.0.2, `oxlint-tsgolint` 7.0.2002 → 7.0.2003,
  `prettier` 3.9.8 → 3.9.9, `vite` 8.3.0 → 8.3.1, and `vitest` 5.0.1 → 5.0.2.
  No application behavior changed.

## [1.18.6] - 2026-09-27

### Changed

- Cancel unused Search and Guardian requests when searches or character selections
  change. Other consumers retain shared reads, and canceling a read during session
  refresh preserves the refresh rotation and replacement session for other callers.

## [1.18.5] - 2026-09-27

### Changed

- Share concurrent cold Records profile reads across Catalysts, Crafting, and
  Seals. Refresh and credential changes isolate new work, caller cancellation
  leaves other waiting requests intact, and Manifest changes preserve reusable
  profile data.

## [1.18.4] - 2026-09-27

### Changed

- Share concurrent cold Collections analysis reads across summary, Weekly, and
  digest consumers for the same membership and credentials. Refresh and Manifest
  changes isolate replacement work; caller cancellation does not interrupt other
  waiting requests, and abandoned work cannot populate the cache.

## [1.18.3] - 2026-09-27

### Security

- Pin the Go builder and pgAdmin images to reviewed multi-platform digests,
  preserving their version tags and eligibility for daily dependency updates.

## [1.18.2] - 2026-09-26

### Security

- Bound upstream JSON responses to 32 MiB, Manifest downloads to 128 MiB, and
  extracted Manifest databases to 1 GiB. Oversized responses are rejected even
  when upstream size headers are absent or incorrect.
- Remove partial Manifest files after failed reads, extraction, or file closure,
  and retain the previous installed Manifest when a replacement is rejected.

## [1.18.1] - 2026-09-26

### Security

- Frontend static assets retain the same security headers as HTML responses,
  including conditional and missing-asset responses, without changing caching.
- App JWT validation accepts only HS256 tokens with the Guardian Tracker issuer
  and a valid expiration. Session-less development tokens remain supported.

## [1.18.0] - 2026-09-26

### Added

- DIM-format imports now record an immutable import ID and optional file title
  on each newly saved roll target. Re-imported duplicates keep their original
  provenance; older and individually saved targets remain ungrouped.
- The Roll targets page lists import groups with their remaining target counts
  and a confirmed delete action. Delete one import and import its file again
  without removing targets from other imports. Import deletion is scoped to the
  signed-in membership and supports batches larger than the manual selection
  limit.

## [1.17.3] - 2026-09-25

### Changed

- The agent-mirror generator is now the shared cross-repository script
  `scripts/sync-agents.mjs` (replacing `scripts/sync-agent-configs.mjs`), with
  `npm run sync:agents:check` for the CI drift gate. Generated files carry a
  one-line banner; non-`SKILL.md` skill files are copied byte-for-byte with no
  banner; binary skill assets are copied as raw bytes; and emptied generated
  directories are pruned. Codex agents whose tool list grants no file-writing
  tool (`code-reviewer`, `penetration-tester`) now get `sandbox_mode = "read-only"`.
  A `--hook` mode supports a Claude Code PostToolUse hook; the unused `--root` flag is gone.

## [1.17.2] - 2026-09-25

### Changed

- The Compose PostgreSQL services and the `postgres-specialist` agent example
  moved to the rebuilt `postgres:18.6-alpine3.24` image digest.

## [1.17.1] - 2026-09-25

### Changed

- Frontend dependency updates: `@tanstack/react-query` 5.103.2, `jsdom` 30.1.1,
  and `oxlint` 1.85.0.

## [1.17.0] - 2026-09-24

### Added

- Still-chasing roll targets now show the closest owned copy when it satisfies
  at least one, but not all, unique target perk columns. The Roll targets page and per-weapon
  item drawer report “Your best copy has X of Y target perks,” show the copy's
  full resolved perks, and highlight the ones that contributed to its score.
  Equal scores keep a stable owned-copy order rather than introducing another
  hidden quality signal.

## [1.16.1] - 2026-09-24

### Changed

- The hermetic browser suite now serves owned weapon rolls from fake Bungie,
  including an enhanced perk plug, and verifies wanted, unmatched, and unwanted
  roll-target states through the real frontend and API stack instead of covering
  only the inventory-read failure path.

## [1.16.0] - 2026-09-23

### Added

- A weapon's detail drawer in Collections now has a **Your roll targets**
  section, directly under its possible perks, for accounts with the roll-targets
  feature. It shows:
  - each copy you own that matches one of your saved rolls, with the matching
    perks highlighted and a badge for every roll that copy satisfies
  - the rolls you saved for this weapon that you are still chasing
  - a collapsed note of copies that match a roll you marked unwanted
  - a link to the Roll targets page

  An account below the feature's tier sees a short note that it is an Alpha
  feature instead. If your owned weapons cannot be read, the weapon's saved rolls
  still show, marked "match status unknown", with Reconnect or Retry. The drawer
  checks your inventory only once the feature is confirmed available and the
  item is a weapon, and it shares that check with the Roll targets page.

## [1.15.0] - 2026-09-23

### Added

- A **Roll targets** page (`/rolls`, after Wishlist in the sidebar) for accounts
  with the roll-targets feature (alpha tier). It leads with what you are still
  chasing: every saved roll you do not yet own, grouped by weapon, with its
  perks and your note. By default it shows weapons you have collected or put on
  your wish list, says how many others it is hiding, and can show them all.
  Below that, **You have it** lists each saved roll with the copies you own that
  satisfy it, their perks, and the matching ones highlighted. Rolls you marked
  unwanted that you own sit in a collapsed section at the bottom.
- Import a DIM-format file from the page, by choosing the file or pasting its
  text. The result shows right away: counts first, then every line that did not
  import, grouped by reason and explained in plain language.
- Edit a saved roll's note in place, delete several rolls at once, or delete
  them all after a confirmation.
- If your owned weapons cannot be read (Bungie needs reconnecting, the item
  database is still downloading, or Bungie is unavailable), your saved rolls
  still show, marked "match status unknown" instead of "still chasing", with a
  Reconnect or Retry button.

### Fixed

- The API now allows `PATCH` in its cross-origin preflight response. Without it a
  browser silently refused to edit a roll target's note.

## [1.14.0] - 2026-09-23

### Added

- You can delete several saved rolls at once, or all of them, with
  `POST /api/rolltargets/bulk` (`{"action":"delete","ids":[…]}` or
  `{"action":"delete_all"}`). It answers how many were deleted and how many
  were skipped. An id that is missing or belongs to someone else is skipped and
  counted, never reported back, the same way the wish list's bulk actions work.
  This is what makes a large DIM-format import reversible.
- A DIM-format import line that could not resolve a perk now says which perk and
  why: an `unresolved` object with the perk hash, its name when known, and a
  reason (`not-in-pool`, `ambiguous`, or `not-a-weapon-perk`).

### Changed

- Roll targets are now behind the `god-roll` feature flag at the alpha tier, and
  that flag is switched on by this release. Alpha and admin accounts keep
  access; a standard or beta account gets `403 TIER_LOCKED` from every
  `/api/rolltargets` route until it opts into alpha.
- Import report details are plain language and no longer carry internal error
  prefixes.

## [1.13.2] - 2026-09-23

### Fixed

- A roll saved for any weapon now has its perk names checked, the same way a
  roll saved for one weapon is. A name no weapon can roll is refused instead of
  being saved as a target that could never match, and a real name is stored in
  the game's own spelling whatever case you typed it in.
- Importing a DIM-format file no longer saves an any-weapon line whose perks turn
  out to be something other than a weapon perk (a mod, for example). The import
  report lists that line as an unresolved perk.

## [1.13.1] - 2026-09-23

### Fixed

- Checking your owned weapons against your saved rolls while the item database
  is still downloading now says so — "try again in a moment" (503
  `MANIFEST_NOT_READY`) — instead of failing with a generic server error. Saving
  and importing rolls already behaved this way.
- When Bungie itself refuses or rate-limits the inventory read behind roll
  matching, the response now says that (429 `RATE_LIMITED`, 502 `BUNGIE_ERROR`),
  the same way every other Bungie-backed page does, rather than reporting an
  internal error.

## [1.13.0] - 2026-09-22

### Added

- Guardian Tracker can now tell you which weapons you own match the rolls you
  saved. It reads your vault, your characters' inventories and what they have
  equipped, works out the perks currently in each weapon's perk columns, and
  compares them to your saved roll targets.

  A roll matches when every perk it names is present. Extra perks do not stop a
  match — a saved roll says what has to be there, not what must not be. Rolls
  you marked unwanted are reported separately, as copies you can safely
  dismantle, and a roll marked for any weapon is checked against every weapon
  you hold.

  Saved rolls that nothing you own satisfies are reported too. Those are the
  rolls still worth chasing, and a result that showed only matches would hide
  them.

  Three situations stay clearly apart: your Bungie connection has lapsed and
  needs reconnecting, your inventory could not be read at all, and your
  inventory was read and nothing matched. The middle one never renders as the
  last.

## [1.12.0] - 2026-09-22

### Added

- Roll targets are now reachable over the API. Saved rolls can be listed,
  created, edited and deleted, and a DIM-format file can be uploaded to import
  in bulk. The import response reports every line of the file, so a line that
  did not come across says why rather than quietly going missing.

  A roll may name a weapon or apply to any weapon, and may be marked wanted or
  unwanted; leaving the stance out means wanted. Creating a roll the weapon
  cannot produce is refused rather than saved to never match.

  Every endpoint acts only on the signed-in player's own saved rolls, taken from
  the session rather than from anything the request supplies. A roll belonging
  to someone else is reported as missing, the same as one that does not exist.

  There is still no screen for this — the player-facing surface is separate
  work.

## [1.11.0] - 2026-09-22

### Added

- A wish list file exported from Destiny Item Manager can now be imported into
  roll targets. Every line of the file is reported back with what became of it —
  imported, skipped, already saved, unknown weapon, unresolved perk, unsupported
  or malformed — so a line that did not come across says so instead of quietly
  disappearing.

  DIM files identify a perk by its ordinary version and expect the reader to
  recognise the enhanced one too. Guardian Tracker does, resolving both to the
  single perk they name. Where a name is genuinely ambiguous the line is
  reported rather than guessed at.

  Re-importing the same file is harmless: an identical roll is recognised and
  left alone, and a roll you wrote by hand is never overwritten.

### Changed

- Roll targets now carry the two forms a DIM file uses that they previously
  could not. A roll can be marked **unwanted** — the combination you want to be
  told about so you can dismantle it — and a roll can apply to **any weapon**
  rather than naming one.

  A weapon may now hold several saved rolls, which is how wish lists are
  normally written; only saving the identical roll twice is refused. This
  replaces the one-roll-per-weapon limit from the previous release. Nothing was
  reachable from the app yet, so no saved data changes meaning.

## [1.10.2] - 2026-09-22

### Changed

- Updated `@types/node` 26.6.1 → 26.6.2 in the frontend (Dependabot). No
  application behavior changed.

## [1.10.1] - 2026-09-22

### Changed

- Updated the `alpine` base image 3.24.1 → 3.24.2 for the API service
  (Dependabot). No application behavior changed.

## [1.10.0] - 2026-09-22

### Added

- Guardian Tracker can now store **roll targets** — the perk combination you
  want on a specific weapon, as opposed to a wish list entry, which saves a
  wanted item with no perk dimension. A target names one weapon and the perks
  that must all be present on it; one target per weapon, so wanting a different
  roll on the same gun is an edit rather than a second entry.

  A target is checked against the weapon's own perk pool before it is saved, so
  a perk the weapon cannot roll is refused outright instead of being stored to
  quietly never match. Two outcomes that look alike are kept apart: an item that
  simply is not a weapon with perk columns, and a perk pool that could not be
  read at all. Notes are limited to 500 characters, counted the way the wish
  list counts them, so accented characters and emoji cost one each.

  Targets record perk **names**, not the game's internal plug identifiers. A
  perk's normal and enhanced versions are two different identifiers sharing one
  name, with nothing in the manifest linking them, so storing an identifier
  would have quietly stopped matching the moment an enhanced copy dropped.

  Nothing is exposed over the API yet — this release adds the storage and the
  rules. Running without a database reports roll targets as unavailable rather
  than as empty.

## [1.9.0] - 2026-09-22

### Added

- A weapon's perk columns now carry the plug hashes behind each perk name, as an
  index-aligned `plugs` array on every column of `GET /api/items/:hash/perks`.
  Each entry names the perk and gives its unenhanced and enhanced plug hashes,
  or `0` where that variant does not exist in the socket's pool. Existing fields
  are unchanged, so current consumers need no update.

  The columns already collapsed a perk's base and enhanced variants into a
  single name — the two share one — and then discarded the hashes that made them
  distinguishable. Keeping them is what lets a saved perk preference identify a
  perk rather than merely spell it.

  The Manifest links the two variants with no field in either direction, so the
  pairing is derived: they share a display name and plug category and differ
  only in tier and in their displayed item type ("Barrel" versus "Enhanced
  Barrel"). Tier is not a reliable signal and the variants routinely share no
  underlying perk, which leaves the displayed-type convention. That convention
  is only trustworthy inside a single socket's own pool, because perk names
  collide across the Manifest as a whole — "Outlaw" and "Psychohack" each name
  several unrelated plugs. A perk that still does not resolve to one plug per
  variant within its pool is flagged `ambiguous` instead of being resolved to
  whichever plug happened to be listed first, so a caller can tell a real answer
  from a guess.

## [1.8.3] - 2026-09-21

### Changed

- Updated six frontend dependencies (Dependabot): `@tanstack/react-query`
  5.102.8 → 5.103.1, `react-router` 8.3.1 → 8.4.0, `@types/node` 26.5.1 →
  26.6.1, `jsdom` 30.0.1 → 30.1.0, `oxlint-tsgolint` 7.0.2001 → 7.0.2002, and
  `prettier` 3.9.6 → 3.9.8. No application behavior changed. Run `npm install`
  in `frontend/` before a local `format:check`; a stale local Prettier reports
  clean while CI disagrees.

## [1.8.2] - 2026-09-20

### Fixed

- The repository policy that guards the `@testing-library/jest-dom` matcher-type
  shim told an incomplete story when it fires. Once upstream jest-dom stops
  shipping the Vitest 4 assertion shape, deleting the shim and its lint override
  — the only two steps the failure message named — satisfies the policy's
  consistency check and then falls through to the same unconditional failure, so
  `Format Check` would have stayed red for anyone who followed the instructions
  literally. The message is now a three-step procedure that also names removing
  the policy test and its `ci-cd.yml` and `AGENTS.md` entries. No behavior or
  pass/fail condition changed; the shim itself is still required, because
  jest-dom 7.0.1 remains the latest release and still augments
  `Assertion<T = any>`.

## [1.8.1] - 2026-09-20

### Fixed

- The `go-services` agent guide listed the database migrations but skipped
  `0007_onboarding.sql`, jumping straight from `0006` to `0008`. That migration
  adds `user_preferences.onboarded_at`, the column behind server-authoritative,
  irreversible onboarding completion, so the gap hid a live schema detail from
  anyone working from the guide. Application behavior is unchanged.

## [1.8.0] - 2026-09-18

### Added

- The Dashboard shows what you acquired while you were away. A visit begins on a
  page load more than two hours after your last recorded activity, and the panel
  lists the collectibles obtained since the previous one. The digest is computed
  once when a visit starts and stays fixed for its duration, so navigating away
  and back re-shows it rather than clearing it, and it survives an application
  restart.
- `GET /api/digest/:membershipType/:membershipId` returns that digest for the
  authenticated membership. It reports three distinct outcomes: a first visit,
  which starts tracking rather than reporting a whole collection as new; a
  computed digest, which may legitimately contain nothing; and an unavailable
  digest, which is a quiet state rather than an error.

### Changed

- Guardian Tracker now keeps one durable record of previously observed Bungie
  data: a `digest_state` row per account holding the visit clock, the collected
  baseline, and the current visit's outcome. The baseline is written only from a
  successful read of a public Destiny profile, so a private or failed read leaves
  the previous baseline standing instead of reporting the whole collection as
  newly acquired on the following visit. Collections remain read through the
  existing cache; no additional Bungie refresh is forced.

## [1.7.7] - 2026-09-18

### Added

- Documented the accepted design for an in-app since-last-visit digest, which
  reports the collectibles acquired while the player was away. A membership-keyed
  store owns a snapshot of the collected set and a visit clock, a visit begins on
  a page load or login more than two hours after the last recorded activity, and
  the digest is the additive difference between a fresh read and that snapshot.
  The snapshot is written only from a successful read whose collectibles privacy
  is public. Implementation remains unscheduled, and the separate notifications
  and digests item stays gated on the public deployment decision.

## [1.7.6] - 2026-09-18

### Changed

- The changelog now documents `v1.7.2` through `v1.7.5`. Those four releases
  merged as Dependabot pull requests, which `Changelog Version` exempts, so each
  minted a version tag with no entry. The sections below were reconstructed from
  the tagged diffs.

## [1.7.5] - 2026-09-18

### Changed

- Updated the pinned CI actions `docker/setup-buildx-action` from 4.3.0 to 4.4.0
  and `docker/build-push-action` from 7.3.0 to 7.4.0, each to its reviewed release
  commit.

## [1.7.4] - 2026-09-18

### Changed

- Updated the pinned `postgres:18.6-alpine3.24` image digest across the three
  Compose PostgreSQL services and the `postgres-specialist` agent guide. The
  PostgreSQL version is unchanged.

## [1.7.3] - 2026-09-18

### Changed

- Updated frontend dependencies: `@tanstack/react-virtual` from 3.14.12 to
  3.14.13, `@vitest/coverage-v8` and Vitest from 5.0.0 to 5.0.1, and Oxlint from
  1.82.0 to 1.83.0.

## [1.7.2] - 2026-09-18

### Changed

- Updated the frontend Node toolchain from 26.8.2 to 26.9.0, covering `.nvmrc`
  and the pinned base images in all three frontend Dockerfiles. Node remains
  build and development tooling only; the deployed frontend runtime is nginx.

## [1.7.1] - 2026-09-17

### Changed

- The roadmap records the scope of god-roll and owned-roll insights. The feature
  is now called roll targets, so it stays distinct from the wish list of items to
  acquire. Targets are authored by the user, who can also import a DIM-format wish
  list file they supply; no third-party roll data is bundled or fetched. It still
  waits on a fresh owner capture of owned-item sockets before its data design.
- The roadmap now states that Guardian Tracker is a local-only application.
  Notifications and digests, shareable collection progress, and metrics each
  name the production deployment decision as their first gate, instead of
  appearing independently actionable.

## [1.7.0] - 2026-09-17

### Added

- Guardian Tracker can be installed as an app from supporting browsers. It opens
  in its own standalone window at the app root, with the dark-tile icon. There is
  no service worker and no offline mode: the installed app loads live data exactly
  as the browser tab does and caches nothing extra.

### Changed

- The browser theme color is now the app's dark chrome (`#04080d`, matching the
  icon tile) instead of a shade that matched no part of the interface. The install
  splash screen uses the page background.
- The web manifest is served as `application/manifest+json` and is excluded from
  the long-lived static-asset cache, so install details update with each deploy.

### Removed

- `guardian-tracker.ico`, a byte-identical copy of `favicon.ico` that was shipped
  but never referenced.

## [1.6.1] - 2026-09-17

### Fixed

- The visual-baseline regeneration commands in the frontend guide now work from
  a git worktree. They read the Compose network name from the running
  `e2e-postgres` container instead of assuming the main checkout's
  `guardiantracker_default`, and both that guide and the browser-test commands in
  `AGENTS.md` note that a worktree without a root `.env` must set `GO_ENV` before
  Compose will read `docker-compose.yml`.
- The roadmap no longer lists per-Guardian progression summaries as remaining
  work. Verified character-scope progressions offered nothing with a current
  earning path, so none are planned; `AGENTS.md` records this as a known
  limitation and the evidence needed to reopen it. With that settled, the
  "Deeper Character-Scoped Surfaces" roadmap item has no remaining shape and is
  removed.

## [1.6.0] - 2026-09-16

### Added

- The Guardian page shows the selected Guardian's current activity, labelled
  best effort, above recent activity. When Bungie reports one, it names the
  activity, its mode, and its playlist, with the time the data was fetched. It
  distinguishes a Guardian that is not in an activity, an activity the Manifest
  cannot name, and current activity that Bungie did not return. A failed request
  reads as unavailable with a retry and leaves recent activity usable. Switching
  Guardians never shows the previous Guardian's activity.
- `GET /api/characters/:membershipType/:membershipId/:characterId/current-activity`
  returns that owner-only state (`ready`, `idle`, `unavailable`, or `unknown`)
  from Bungie profile component 204. It authorizes the full membership pair and
  rejects a character outside the roster before calling Bungie, and it carries
  no membership, character, instance, or definition identifiers and no start
  time.

## [1.5.6] - 2026-09-16

### Changed

- The `/handoff` and `/lets-go` agent skills now work on a machine without the
  Proton Drive desktop client. There, `HANDOFFS_DIR` names a local mirror that
  both skills pull from and push to the cloud `Handoffs` folder through the
  `proton-drive` CLI at the points where the map or a handoff document is read
  or written; the map helper also honours `HANDOFFS_DIR` ahead of `HANDOFF_DIR`.

## [1.5.5] - 2026-09-16

### Changed

- Bumped the frontend runtime image to `nginxinc/nginx-unprivileged`
  1.31.6-alpine3.24 (Dependabot, #329).

## [1.5.4] - 2026-09-16

### Changed

- Bumped `tailwind-merge` from 3.6.0 to 3.7.0 in the frontend (Dependabot, #330).

## [1.5.3] - 2026-09-16

### Added

- Guardian Tracker now has a real icon set. Browsers, bookmarks, and mobile home
  screens show the aqua-cyan mark on its dark tile instead of a generic default:
  a multi-resolution `favicon.ico`, a scalable SVG favicon where supported, 16x16
  and 32x32 PNGs, and a 180x180 Apple touch icon. Until now `index.html` linked a
  `/favicon.ico` that did not exist, so every browser fell back to its placeholder.

## [1.5.2] - 2026-09-15

### Changed

- Updated the frontend `@tanstack/react-virtual` dependency from 3.14.11 to
  3.14.12 (patch release, no behavior change).

## [1.5.1] - 2026-09-15

### Added

- The new `/lets-go` agent skill resumes a repository's active handoff from the
  maintainer's synced handoff folder and marks it consumed, so work picks up on
  another machine exactly once.

### Changed

- The `/handoff` agent skill now warns about work not merged to `main`, publishes
  the handoff document to the synced handoff folder, registers it as the
  repository's active handoff, and closes out with `end-session`. It is now
  maintained in this repository rather than tracked from the upstream skill
  source.

## [1.5.0] - 2026-09-14

### Added

- The owner-only Guardian page now shows completed activities from one bounded
  five-entry recent page for the selected character, with manifest-backed names
  and optional activity time, duration, and private-match context. Independent
  empty, unavailable, reconnect, and request-failure states keep this
  best-effort history from blocking the existing character summary and equipment.

## [1.4.0] - 2026-09-14

### Added

- An owner-only Guardian page follows the selected character and groups their
  current weapons, armor, and equipment with manifest-backed names, icons,
  rarities, and equipped Power when Bungie provides it. Its API validates the
  caller's complete Destiny membership and character roster before returning
  data, and never exposes Bungie item-instance identifiers.

## [1.3.60] - 2026-09-14

### Changed

- Updated React and React DOM from 19.2.8 to 19.3.0, their TypeScript types to
  19.3.0, `@types/node` from 26.5.0 to 26.5.1, and Vite from 8.2.2 to 8.3.0.

## [1.3.59] - 2026-09-14

### Changed

- Refreshed the pinned `nginxinc/nginx-unprivileged:1.31.5-alpine3.24`
  production-image digest.

## [1.3.58] - 2026-09-14

### Fixed

- Local development sign-in through an HTTPS tunnel works again. When sign-in
  starts on `http://localhost:5273` but Bungie redirects to a tunnel callback,
  setting `VITE_OAUTH_COMPLETION_ORIGIN=http://localhost:5273` makes the callback
  forward itself to the local origin before completing. Since `1.3.11`, completing
  on the tunnel origin failed with "Invalid or expired state", because the
  browser withholds the API's `SameSite=Lax` sign-in cookie from that cross-site
  request. Reconnecting Bungie is fixed the same way. The setting is a Docker
  build argument and is empty by default, so production builds are unchanged.

## [1.3.57] - 2026-09-13

### Added

- `npm run board:blockers` lists project-board items whose `Blocked By` text
  still names a blocker that has finished, or a slice label no item carries.
  That text never clears itself when a blocker closes, and a stale entry hides
  the item from the computed ready frontier. The maintainer issue-tracker guide
  and the end-session skill now run it after a slice closes. Its parsing is
  tested in CI; the check itself reads the private board locally.

## [1.3.56] - 2026-09-13

### Fixed

- The weekly recommendations index no longer rescans every collectible to
  rebuild data it already has. A request arriving during a manifest update could
  start a rebuild that ran only after the update's own rebuild had finished,
  repeating a full scan for an identical result.

## [1.3.55] - 2026-09-13

### Changed

- The Collections page keeps its category, filters, search, and item links in
  step through one owner. Changes made in quick succession now always all land,
  instead of relying on a rule that no two could happen at once.
- The category tree now opens down to the selected category whenever it
  changes — including on Back and Forward — rather than only the first time.
  It opens that category's parents; a category with its own subcategories is
  no longer expanded automatically.

### Fixed

- Opening an item while a linked item is still loading no longer gets replaced
  by the linked item when it arrives.

## [1.3.54] - 2026-09-13

### Changed

- Finished consolidating how the app loads and refreshes your data. A check now
  fails the build if a new piece of your Destiny data is added without being
  reloaded by "refresh from Bungie", and the app's pages can no longer reach
  around those owners to fetch or cache data themselves. Nothing on any page
  looks or behaves differently.

## [1.3.53] - 2026-09-13

### Changed

- Your card style and "for you" badge settings now have a single owner that
  keeps each Destiny account's settings separate, keeps other open tabs in step,
  and sends only one save at a time — combining quick successive changes into
  one.

### Fixed

- Changing a setting when it could not be saved no longer looks like it worked:
  the control goes back to your saved value and Settings tells you it did not
  save.
- Signing in with a different Destiny account no longer briefly shows the
  previous account's card style and badge settings.
- The welcome tour no longer depends on a previous account's onboarding, and no
  longer appears when your settings could not be loaded or were loaded while
  saving was unavailable.

## [1.3.52] - 2026-09-13

### Changed

- Consolidated seal and triumph progress behind a single owner. The Triumphs &
  Seals page shows the same seals, sorting and objective drill-downs, and
  "refresh from Bungie" still reloads them. This is the last of the planned
  resource migrations: every piece of your Destiny data a refresh reloads now
  goes through its own owner rather than being named from outside.

### Fixed

- A seal with no triumphs no longer breaks the Triumphs & Seals page. The server
  can send such a seal's triumph list as empty-by-omission, which the page did
  not expect; it now shows the seal with no triumphs listed.

## [1.3.51] - 2026-09-13

### Changed

- Consolidated weapon crafting pattern progress behind a single owner. The
  Crafting Patterns tab shows the same patterns, filters and states, and
  "refresh from Bungie" still reloads them; this is the tenth of thirteen
  planned resource migrations.

## [1.3.50] - 2026-09-12

### Changed

- Consolidated exotic catalyst progress behind a single owner. The Catalysts
  page shows the same catalysts, filters and states, and "refresh from Bungie"
  still reloads them; this is the ninth of thirteen planned resource
  migrations.

## [1.3.49] - 2026-09-12

### Changed

- Consolidated the Admin Console's member roster, flag configuration and audit
  log behind a single owner. Changing a member's role, enabling or re-gating a
  flag, and filtering the audit log work exactly as before; this is the eighth
  of thirteen planned resource migrations.

## [1.3.48] - 2026-09-12

### Changed

- Consolidated feature flags and your access tier behind a single owner.
  Changing your early-access tier in Settings, or an admin changing a role or a
  flag, still updates which features you can see straight away — and Settings
  now asks the server for that once instead of twice. This is the seventh of
  thirteen planned resource migrations.

## [1.3.47] - 2026-09-12

### Changed

- Consolidated the header's item search behind a single owner. What you type,
  how long it waits before searching, the results it offers and where picking
  one takes you are unchanged; this is the sixth of thirteen planned resource
  migrations.

## [1.3.46] - 2026-09-12

### Changed

- Consolidated how the item drawer looks up an item's possible perks,
  catalysts, and the read-only view shown when a search link points at
  something outside your collections. Nothing the drawer shows or does changes
  here; this is the fifth of thirteen planned resource migrations.

## [1.3.45] - 2026-09-12

### Changed

- Consolidated your character list behind a single owner. The character
  switcher and Settings each asked for it separately and each converted it for
  display with their own copy of the same code. The switcher keeps remembering
  which character you picked, and "refresh from Bungie" still reloads the list.
  Nothing either screen shows or does changes here; this is the fourth of
  thirteen planned resource migrations.

## [1.3.44] - 2026-09-12

### Changed

- Consolidated this week's reset timing, milestones, Xûr inventory and ranked
  actions behind a single owner. The Dashboard and This Week each asked for
  them separately and each decided for itself when it was safe to ask, using
  two different tests for the same condition. Nothing either page shows or does
  changes here; this is the third of thirteen planned resource migrations.

## [1.3.43] - 2026-09-12

### Changed

- Consolidated every read of your collection behind a single owner. Five
  screens — Collections, Cosmetics, the Dashboard, Settings and the onboarding
  tour — previously asked for it separately, and the "refresh from Bungie"
  button existed as two identical copies on two different pages. Nothing about
  what any of those screens shows or does changes here; this is the second of
  thirteen planned resource migrations, and it exists so that a fix to how
  collection data is fetched, cached or refreshed is made once rather than
  found by search.

## [1.3.42] - 2026-09-11

### Changed

- Removing an item from your wish list using the star on the Collections page
  now clears the star immediately instead of a moment later, when the refreshed
  wish list arrives. The Wish list page already behaved this way; the two pages
  ran different versions of the same removal, and they are now the same one.
- Consolidated every wish list read and write behind a single owner. Three pages
  previously asked for the wish list separately and six separate copies of its
  add, remove, priority, notes and bulk operations were spread across two of
  them, each repeating the same cache bookkeeping. There is no other change to
  what any of those pages do; this is the first of thirteen planned resource
  migrations, and it exists so that a fix to wish list behaviour is made once
  rather than found by search.

## [1.3.41] - 2026-09-11

### Fixed

- Corrected agent and type documentation that still named a `manifest.ItemView`
  wire deleted some releases ago. The item-detail endpoint has since been served
  from the canonical acquisition facts, and its response fields never changed, so
  nothing about the API moves here — only the descriptions of it.
- Corrected the documented recipe for adding a task to the project board. The
  flag it told agents to use for a multi-line body is not one the GitHub CLI
  accepts for project items, so the documented command always failed; it is
  replaced by one verified to preserve line breaks and punctuation exactly.

### Changed

- Removed an unreachable fallback from the cosmetics rarity sort. Item rarity is
  already normalized upstream, so the fallback could never be reached, and the
  two sorting call sites now read identically.
- Recorded that the retained design prototype intentionally keeps its original
  "challenging" difficulty colour. The application raised that colour in v1.3.35
  to meet contrast requirements; the prototype is design history rather than a
  specification, so the two differ on purpose.

### Added

- Added a test pinning the cosmetics grid's ordering, which sorts by rarity
  before name. The ordering was previously unverified, so a reversed or dropped
  rarity comparison would not have failed any test.

## [1.3.40] - 2026-09-11

### Changed

- Documentation only: recorded the two dependency releases below, which merged
  without entries. Automated dependency updates are exempt from the check that
  requires one, so their entries are written afterwards rather than not at all.

## [1.3.39] - 2026-09-11

### Changed

- Updated three frontend development dependencies: `@tanstack/react-virtual`
  3.14.10 to 3.14.11, `@types/node` 26.4.1 to 26.5.0, and `oxlint` 1.81.0 to
  1.82.0. Nothing in the app changes; the first backs the cosmetics grid's
  scrolling and the other two are type definitions and the linter, neither of
  which ships to the browser.

## [1.3.38] - 2026-09-11

### Changed

- Updated the PostgreSQL driver `github.com/jackc/pgx/v5` from 5.10.0 to 5.11.0.
  A routine maintenance release with no change to how the app stores or reads
  your data.

## [1.3.37] - 2026-09-11

### Changed

- Internal code organisation only — nothing about the app looks or behaves
  differently. A single 855-line file held most of the shared interface pieces,
  including six that only one screen ever used. Each of those now lives with the
  screen that uses it, and the shared file keeps only the parts genuinely used
  across the app. Five pieces of logic that had been copy-pasted — the
  close-a-menu-when-you-click-elsewhere behaviour, in four places — are now
  single definitions, so a fix to one is a fix everywhere.
- Verified unchanged rather than assumed: the full test suite passes with the
  same number of tests, and every reference screenshot matches pixel for pixel.

## [1.3.36] - 2026-09-11

### Added

- One command, `npm run sync:image-pins`, now updates the container images the
  browser tests are built from. Those images are pinned to an exact version and
  fingerprint, and the version is decided by a different file than the pin lives
  in — so an automated dependency update could only ever change one of the two
  and always arrived with the build already failing. Finishing it meant looking
  up a fingerprint by hand and pasting it in. The command does that lookup and
  rewrites every affected pin instead. Nothing about the shipped app changes;
  routine dependency updates simply stop arriving broken.

### Changed

- The check that catches a mismatched image pin now names the command that fixes
  it, rather than leaving the reader to work out which file and which fingerprint
  it meant.

## [1.3.35] - 2026-09-10

### Fixed

- The difficulty badge on This Week's recommended actions now shows its proper
  colour. Top-ranked suggestions were sending the difficulty in one spelling and
  the page expected another, so those badges quietly rendered in plain grey
  instead of the green, amber or red that tells you at a glance how demanding an
  activity is. Fallback suggestions were unaffected, which is why the page only
  looked wrong some of the time.
- The "Challenging" colour itself is now lighter. Once the badge started drawing
  in that colour, it turned out not to have enough contrast against the row
  behind it to meet the WCAG AA accessibility standard — it was the only one of
  the three difficulty colours that fell short. It stays the darkest and hottest
  of them, and every other place the colour is used simply reads a little
  brighter.

### Changed

- This Week and the Dashboard now read the weekly data through one shared
  translation step rather than each trusting the server's response to already be
  in the shape the page wanted. Both pages already shared a single request; now
  they also share a single interpretation of it, so a difficulty value the app
  does not recognise resolves to an honest "Unrated" instead of silently
  reaching the page as something it cannot display. No content, ordering or
  timing changes.
- This completes the acquisition-recommendation ownership split begun in
  v1.3.4; the recommendation vocabulary is now defined in one place on the
  server and translated in one place in the browser.

## [1.3.34] - 2026-09-10

### Changed

- The This Week page's per-raid "missing" counts are now requested through a
  single narrow question — "how many of my missing items drop here?" — instead
  of the weekly page holding on to the whole recommendation-ranking engine to
  ask it. No behaviour changes: every milestone badge, including the "0 missing"
  badge on a raid you have fully collected, is identical. This is the last
  backend step of the acquisition-recommendation ownership split; only the
  frontend portion remains.
- When that count is unavailable — while the game's item index is still being
  built after startup, or for any milestone that is not a raid or dungeon — the
  page continues to render the milestone with no badge rather than a wrong one,
  exactly as before.

## [1.3.33] - 2026-09-10

### Changed

- Updated the Node.js version used to build and test the frontend from 26.8.1
  to 26.8.2, a patch release. This is build tooling only — the deployed
  frontend is served by nginx and does not run Node.

## [1.3.32] - 2026-09-10

### Fixed

- Very large item lookups against the game's item database can no longer fail
  outright. One of the internal batch reads asked for every item in a single
  query instead of splitting the request into batches like its siblings did, so
  a big enough request could exceed the database's limit on how many values one
  query may carry. It now batches the same way everything else does.

### Changed

- The ten places that read batches of definitions out of the game's item
  database now share one implementation instead of each carrying its own copy of
  the batching, and four internal read methods that nothing called were removed.
  No behaviour changes; this is groundwork that makes the next manifest change
  smaller and harder to get wrong.

## [1.3.31] - 2026-09-09

### Fixed

- Your wish list no longer quietly claims it has forgotten what your items are.
  When the item database could not be read, every saved entry rendered as
  "Unknown Item" and the page looked successful — indistinguishable from the
  items genuinely having been removed from the game. That case now says the
  item database is still downloading, the same as everywhere else in the app,
  and an item that really has left the game still keeps its own row with your
  priority and notes intact.
- Saving an item can no longer report a failure for a save that actually
  worked. Adding an item looked it up a second time after storing it, so a
  badly timed item-database update could return an error for an entry that was
  already on your list — and trying again would then say it was a duplicate.
- Editing the priority or notes on an item that has left the game now works
  even while the item database is being updated, instead of depending on when
  the edit happened to land.

### Changed

- Armor on your wish list now shows what it is — "Helmet", "Gauntlets", and so
  on — instead of just "Armor". The wish list previously worked out item
  details on its own; it now reads the same source the collection grid and item
  detail already use, so an item reads the same everywhere. Weapons and
  everything else are unchanged.
- Opening your wish list looks items up once for the whole list rather than
  once per item, so a long list loads with a single lookup instead of dozens.

## [1.3.30] - 2026-09-09

### Fixed

- The documented local Staticcheck command now pins the Go toolchain, so it
  actually checks the code. Staticcheck 2026.1 is compiled by whatever Go is
  active, and on a newer toolchain it cannot decode the standard library's
  export data — it fails while loading and analyzes nothing. Every error names
  a standard-library package rather than project code, and the empty output
  afterwards is indistinguishable from a clean run, so an unpinned run reads as
  "no findings". `go.mod`'s `toolchain` directive is a floor rather than a pin
  and does not prevent it. `AGENTS.md` and `SETUP.md` now say why the prefix is
  there, so it is not mistaken for noise. CI was never affected: it installs the
  pinned Go before running.

### Added

- A repository policy test for that pin, so it cannot drift. Rather than naming
  the Go release a fifth time, it derives the expected value from the workflows'
  `GO_VERSION` and fails the build if the documented commands, the two
  workflows, or `go.mod`'s toolchain stop naming the same release. It also
  records the one deliberate exemption — CI's own invocation stays unpinned
  because the job already installed that Go, and a second inline pin would be a
  duplicate that could drift on its own.

## [1.3.29] - 2026-09-09

### Fixed

- Refreshing your data now actually means the next thing you load is fresh.
  Refreshing cleared the stored copies of your collection, characters,
  catalysts, crafting patterns, and seals, but a request that had already
  started fetching in the background could finish a moment later and quietly
  put its older copy back. The refresh said it worked and the next page you
  opened could still show you the data from before it. Anything already
  loading when you refresh now still finishes for the page that asked for it,
  but is no longer kept for the next one. Refreshing your own data has never
  affected anyone else's, and still does not.

## [1.3.28] - 2026-09-09

### Fixed

- Requests for your collection, characters, catalysts, crafting patterns, or
  seals now have to name the platform you actually signed in on, not just your
  membership number. Naming a different platform is refused before the app
  contacts Bungie or touches any cached data. This never exposed anyone else's
  data — the membership number was always checked against your own sign-in, and
  a mismatched platform names an account that does not exist rather than
  someone else's — but it did spend a Bungie request and leave stray cache
  entries behind. Refused requests now stop cleanly instead of continuing.

### Changed

- The collections summary and the full collection are now two separate reads
  rather than one read trimmed down. The Dashboard's summary does no item work
  and makes no vendor request at all, so it stays cheap; the full grid gets one
  complete answer per item — what the item is, whether you own it, and where it
  is on sale right now — instead of three separate lists that could disagree.
  What the app sends to the browser is unchanged.
- Vendor availability is now joined only for the full collection, only after
  your ownership data has loaded, and only for items your collection actually
  tracks. It stays best effort: if vendor data is unavailable, the collection
  still loads with nothing marked on sale rather than failing, and one request's
  vendor rotation is no longer able to linger into later reads.
- Refreshing a membership is now one operation owned by the collections service
  rather than a list the web layer kept, so the refresh still reaches
  collections, characters, and records without the route having to know that.

## [1.3.27] - 2026-09-09

### Changed

- The wish list now owns what a saved entry means. Priorities, note limits,
  bulk-selection rules, and the difference between "already saved", "not
  found", and "no database" are decided in one place instead of being spread
  across the HTTP handler and PostgreSQL error codes. Every wish list status
  code, error code, and message stays exactly as it was.
- Saving an item while the item database is unreadable now fails with the same
  "still downloading" response the rest of the app uses, rather than silently
  saving an item nothing could confirm exists. An item the database has read
  and does not contain is still refused as an unknown item.
- This Week reads saved items through a single narrow question instead of
  reaching into wish list storage. It still drops personalization rather than
  failing when the wish list cannot be read, and now records that it did.

### Fixed

- Wish list notes are measured in characters rather than bytes, so notes
  containing emoji or accented characters are no longer rejected below the
  500-character limit the database itself enforces.

## [1.3.26] - 2026-09-09

### Changed

- Updated `golang.org/x/time` from 0.15.0 to 0.16.0 in the API service.

## [1.3.25] - 2026-09-09

### Changed

- Collections now reads every item's name, icon, type, rarity, acquisition
  sources, and farm-only status from the shared item-facts owner instead of
  deriving its own projection from the manifest. The collection grid and item
  drawer can no longer describe the same item differently. The REST shape and
  the values it carries are unchanged.
- A manifest swap now refreshes a cached collection analysis under a generation
  fence: the manifest-derived half is rebuilt from one coherent manifest, the
  rate-limited Bungie ownership fetch is kept, and analysis that began before
  the swap can still answer its own request but is never left behind for the
  next one. A swap also costs one shared catalog read rather than a manifest
  query per active membership.
- The API notifies the item-facts owner of a new manifest before Collections,
  so a collection analysis can never pair a new presentation tree with facts
  from the manifest it replaced.

## [1.3.24] - 2026-09-08

### Fixed

- `CHANGELOG.md`'s reference-link footer now defines every released version.
  Eight releases (1.3.16 through 1.3.23) had a version heading but no link
  definition, so those headings rendered as plain text, and `[Unreleased]`
  compared against a tag eight releases stale.

### Added

- A repository policy test for that footer, so it cannot fall behind again. It
  requires a definition per released section, rejects definitions for sections
  this file no longer holds, checks each one compares from the section directly
  below it, and holds `[Unreleased]` to the newest release. The `/ship` skill now
  writes the footer alongside the version section, including for the bot releases
  it backfills.

## [1.3.23] - 2026-09-08

### Added

- A repository policy test that keeps the jest-dom matcher type shim tied to the
  upstream gap it covers. It fails `Format Check` once
  `@testing-library/jest-dom` stops shipping the Vitest 4 assertion shape, so the
  shim is deleted rather than left in place indefinitely — a redundant type
  augmentation keeps working and would redden no other check. It also fails if
  the shim and its scoped lint exemption are ever separated.

## [1.3.22] - 2026-09-08

### Changed

- Updated Vitest and `@vitest/coverage-v8` from 4.1.11 to 5.0.0.

### Fixed

- Restored jest-dom matcher types under Vitest 5, which inlined `@vitest/expect`
  and dropped the `jest.Matchers` bridge that carried them into `expect(...)`.
  jest-dom's own entry point augments the Vitest 4 assertion shape, which cannot
  merge with the current one, so every matcher silently lost its type while
  continuing to work at runtime. The types are restored through Vitest's
  documented extension point for third-party Jest matcher libraries, not by
  suppressing type checking.

## [1.3.21] - 2026-09-08

### Fixed

- Corrected the frontend visual-baseline documentation: repository policy tests
  detect a stale Playwright image pin but do not update it. A `@playwright/test`
  bump arrives through Dependabot's npm ecosystem, which does not edit
  Dockerfiles, so `ARG PLAYWRIGHT_IMAGE` in `frontend/Dockerfile.playwright` must
  be bumped by hand — tag and digest. The note now names the checks that fail
  until it is, and records that a Playwright bump does not by itself invalidate
  the committed baselines.

## [1.3.20] - 2026-09-08

### Changed

- Updated Playwright from 1.62.1 to 1.63.0, including the pinned
  `mcr.microsoft.com/playwright` image used to regenerate visual baselines.

## [1.3.19] - 2026-09-08

### Changed

- Updated `github.com/mattn/go-sqlite3` from 1.14.50 to 1.14.52.

## [1.3.18] - 2026-09-07

### Changed

- Updated `@testing-library/user-event` from 14.6.6 to 14.6.7, `@types/node`
  from 26.4.0 to 26.4.1, `@types/react-dom` from 19.2.5 to 19.2.7, Oxlint from
  1.80.0 to 1.81.0, and PostCSS from 8.5.26 to 8.5.28.

## [1.3.17] - 2026-09-07

### Changed

- Updated the frontend runtime image digest for nginx-unprivileged
  1.31.5-alpine3.24.

## [1.3.16] - 2026-09-07

### Security

- Capture private-workspace bootstrap diagnostics and report value-free failures,
  cleaning temporary Git configuration and reference files on handled failures.
- Validate tracked paths, committed ignore rules, and symlinks before cloning;
  install through an ignored staging directory and preserve existing private
  clones and their uncommitted files.
- Remove tracing and injected Git routing controls from bootstrap child
  environments. Clarify the limits of repository-URL privacy in process arguments.

### Changed

- Require agent-completed work to record remaining human actions as private
  follow-up issues on the project board, with linked step-by-step private-wiki
  procedures and completion evidence. Apply the handoff contract during
  documentation updates, shipping, session closeout, and wizard delivery.

### Fixed

- Accept equivalent filesystem paths when validating bootstrap repository roots
  and use portable file URLs for the Windows regression harness.

## [1.3.15] - 2026-09-06

### Security

- Record successful session refreshes in the audit trail using verified
  membership/session identifiers and existing request metadata, without storing
  tokens or cookie values. Audit-write failures preserve the refresh response.
- Display successful refresh events as “Session refreshed” in the admin Audit
  Log, including its existing Sessions filter.

## [1.3.14] - 2026-09-06

### Security

- Refuse self-service role changes when the current database role is admin,
  including requests that began before a concurrent promotion. Commit permitted
  changes and their audit events together; audit failures roll back the change.
- Clear the local role cache after successful bootstrap administrator promotion.
  Self-service changes retain existing sessions and record the authoritative
  previous role in the audit trail.

## [1.3.13] - 2026-09-06

### Security

- Require PostgreSQL server identity verification in production guidance using
  `verify-full`, the intended hostname, and a trusted CA configuration. Document
  runtime certificate mounting and staging verification while retaining local
  development defaults.
- Add a real pgx TLS regression proving trusted matching certificates succeed
  and untrusted or wrong-host certificates fail before authentication traffic.

## [1.3.12] - 2026-09-06

### Security

- Exclude local environment variants, keys, certificates, browser credentials,
  and generated artifacts from backend and frontend Docker build contexts while
  retaining required sources and value-free root environment templates.
- Verify build-context isolation before CI image builds using real Docker
  probes with synthetic files, including checks that required sources remain
  available and untested Dockerfile-specific policies cannot bypass validation.

## [1.3.11] - 2026-09-06

### Security

- Bind OAuth login and reconnect completion to a short-lived HttpOnly browser
  transaction cookie. Completion requires the matching signed state and cookie;
  the latest sign-in attempt supersedes earlier pending attempts across tabs.
- Coordinate authorization start and reconnect through the shared browser
  lifecycle lock so concurrent responses cannot overwrite a newer transaction.
  Both operations now require Web Locks support.

## [1.3.10] - 2026-09-06

### Fixed

- Clear and replace account-bound query caches and reset provider state on logout
  or membership changes. Late query responses, optimistic rollback, and delayed
  mutations cannot restore the departing account's data or act for its replacement.
- Reset local preferences, reconnect intent, and weekly checklist marks at account
  boundaries while preserving collection filters and membership-specific character
  choices. Same-membership token refresh retains caches, checklist marks, and
  unsaved editor state.
- Handle application-shell sign-out failures consistently with Settings.

### Changed

- Completed ADR 0017's browser session projection with identity cleanup at
  application composition and regression coverage for cross-tab account changes,
  logout, delayed work, and application remounts.

## [1.3.9] - 2026-09-06

### Changed

- Routed login, authenticated requests, refresh, and logout through one browser
  session client. React now observes its atomic access-token/user projection;
  valid legacy storage migrates automatically. Login completion and refresh
  require Web Locks support for coordination across tabs.

### Fixed

- Coordinated concurrent tab refreshes so requests share one cookie rotation and
  replacement token. Kept request retries and reconnect navigation bound to the
  initiating session, and preserved local logout finality.
- Removed duplicate profile reads and auth storage/event handling from the
  frontend. Identity-bound query-cache cleanup remains a separate follow-up.

## [1.3.8] - 2026-09-04

### Changed

- Updated the API builder image from Go 1.27.0-alpine to 1.27.1-alpine and the
  frontend runtime from nginx-unprivileged 1.31.4-alpine3.24 to
  1.31.5-alpine3.24.

## [1.3.7] - 2026-09-04

### Fixed

- Made the efficiency engine's generation-fencing test deterministic. It failed
  intermittently under full-suite load and on CI, where it could block an
  unrelated merge. The manifest generation fence itself was correct and is
  unchanged: the test's fixture keyed its rows on a call counter, so a
  legitimate second rebuild of the same generation received a later
  generation's data and resembled a stale publish. The fixture now returns the
  rows belonging to the installed manifest version, and it stops accepting new
  builds before releasing the obsolete one, so the assertion reflects the
  fence's verdict rather than the order the Go scheduler happened to pick.

## [1.3.6] - 2026-09-04

### Added

- Recorded ADR 0022: task status lives on GitHub Issues and a linked project
  board, while interface contracts and agent operating context stay in the
  repository. The dividing line is whether the content changes when a pull
  request merges. It supersedes exactly one statement in ADR 0001 —
  implementation handoffs no longer belong under `private/` — and ADR 0001 now
  links back to it.
- Added a `Work Tracking` section to `AGENTS.md` covering the board, the
  public-repository-by-default rule for filing issues, the draft-versus-issue
  convention that keeps the open-issue list readable as live status, and the
  rules every architecture-deepening slice must satisfy. Those slice rules were
  previously reachable only from a private planning file.
- Documented `gh project` command forms in `docs/agents/issue-tracker.md`,
  including that a draft item cannot carry a native issue dependency and must
  record its order in the `Blocked By` field until it is converted.

### Changed

- The `end-session` skill now advances the project board rather than a private
  status document, so closing a session no longer recreates the file this
  release retires.

### Fixed

- Restored the missing `1.3.4` and `1.3.5` changelog comparison links and
  corrected the `Unreleased` comparison base, which still pointed at `v1.3.3`.

## [1.3.5] - 2026-09-03

### Changed

- Routed every batched Manifest hash lookup through the existing signed-id
  helper and added its inverse for reading ids back, resolving the code-scanning
  finding that a user-supplied item hash reached a narrowing integer conversion.
  The signed-id encoding is unchanged, so Manifest lookups behave identically for
  every hash, including those above 2^31 that the Manifest stores as negative
  ids.

## [1.3.4] - 2026-09-03

### Changed

- Centralized weekly acquisition recommendation policy in a dedicated planner,
  with typed canonical difficulty tiers and generation-safe Efficiency index
  rebuilding that retains the previous complete recommendations during a
  Manifest replacement.

## [1.3.3] - 2026-09-03

### Added

- Added the framework-neutral browser-session client foundation with atomic
  token/user projection storage, legacy-state migration, stale-work fencing,
  cross-tab adoption, Web Locks lifecycle coordination, and production browser
  adapters; application callers remain on the existing auth path until the
  follow-up cutover.

## [1.3.2] - 2026-09-02

### Changed

- Promoted the browser E2E and accessibility job to a required pull-request
  check after its stabilization threshold, while keeping visual regression
  advisory.

## [1.3.1] - 2026-09-02

### Fixed

- Made the Windows private-workspace portability test isolate its unavailable
  1Password CLI fixture from a real `op.exe` installed later on the host PATH.

## [1.3.0] - 2026-09-02

### Added

- Added `npm run sync:main` to safely move clean public and optional private
  checkouts to `main` and fast-forward them from `origin/main`, with a
  `--skip-private` option for public-only synchronization.

## [1.2.16] - 2026-09-02

### Fixed

- Prevented in-flight Records enrichment loads from repopulating the shared
  weapon-type, exotic-weapon, or catalyst-link caches after a Manifest swap;
  raw per-membership Bungie profile records retain their existing cache
  behavior.

## [1.2.15] - 2026-09-02

### Fixed

- Preserved the Cosmetics tabpanel and its accessible tab relationship when the
  selected ownership filter has no matching items.

## [1.2.14] - 2026-09-02

### Fixed

- Removed the Node private-workspace bootstrap's temporary 1Password reference
  directory when the CLI is unavailable or authorization fails.

## [1.2.13] - 2026-09-01

### Changed

- Refreshed the pinned nginx 1.31.4 frontend runtime image digest.

## [1.2.12] - 2026-09-01

### Changed

- Updated local and container frontend tooling from Node.js 26.7.0 to 26.8.1.

## [1.2.11] - 2026-09-01

### Changed

- Updated React Router from 8.3.0 to 8.3.1.

## [1.2.10] - 2026-09-01

### Changed

- Updated `@tanstack/react-query` from 5.102.3 to 5.102.8,
  `@testing-library/react` from 16.3.2 to 16.3.3, `@types/node` from 26.3.0 to
  26.4.0, and `@vitejs/plugin-react` from 6.1.0 to 6.1.1.

## [1.2.9] - 2026-08-30

### Fixed

- Accepted whitespace-bearing 1Password secret references when their dotenv
  values and command-line arguments are double-quoted.

## [1.2.8] - 2026-08-30

### Fixed

- Omitted the Dashboard's weekly reset countdown while weekly data is loading
  or unavailable instead of displaying a fabricated zero-minute reset.

## [1.2.7] - 2026-08-28

### Added

- Added a repository policy test for local Markdown targets and heading anchors,
  and added provenance headers to every generated Markdown skill reference.
- Added a value-free Minikube Secret example that `setup.ps1` copies without
  overwriting local configuration.

### Changed

- Consolidated public documentation around one owner per subject: durable
  product intent moved from the stale PRD to `docs/product.md`, browser-test
  details moved to the frontend guide, maintainer recovery received a focused
  runbook, and old release notes moved into `docs/changelog/` archives.
- Corrected public-client OAuth, Minikube preparation, Xûr location, frontend
  preferences, route ownership, container-pin ownership, and agent guidance.

### Removed

- Removed the obsolete PRD and wireframe handoff documents after preserving
  current product principles and classifying the remaining design prototype as
  historical.

## [1.2.6] - 2026-08-28

### Changed

- Updated `@tanstack/react-query` from 5.102.2 to 5.102.3,
  `@types/node` from 26.2.0 to 26.3.0, and Oxlint from 1.79.0 to 1.80.0.

## [1.2.5] - 2026-08-27

### Changed

- Updated the pinned frontend runtime image from nginx 1.31.3 to 1.31.4 on
  Alpine 3.24.

## [1.2.4] - 2026-08-27

### Changed

- Updated `@tanstack/react-query` from 5.102.0 to 5.102.2 and
  `@types/react-dom` from 19.2.4 to 19.2.5.

## [1.2.3] - 2026-08-27

### Added

- `npm run bootstrap:private` (root `scripts/bootstrap-private.mjs`) clones the
  optional private companion repository into `private/` from any checkout or
  `git worktree`, resolving its location through 1Password. It finds the
  machine-local `.private-workspace/repository.env.ref` in the current checkout
  or in the main checkout that owns the worktree, accepts `--op-reference` or a
  credential-free `--url` override, refuses to clone over an existing
  `private/`, and keeps the resolved location out of process arguments and
  terminal output. The public-identifier policy test now covers the script.

## [1.2.2] - 2026-08-26

### Changed

- Updated `@tanstack/react-query` from 5.101.4 to 5.102.0.

## [1.2.1] - 2026-08-25

### Changed

- Updated `@testing-library/user-event` from 14.6.5 to 14.6.6.

## [1.2.0] - 2026-08-25

### Added

- Added Windows workspace-portability helpers for optional restoration of the
  independent ignored private documentation workspace, guarded 1Password-backed
  local secret restoration, and value-free public/private workspace status. The
  public setup path remains usable without private access, private branch names
  are redacted by default, and secret targets must be ignored and absent before
  restoration.
- Added public-safe VS Code settings and tasks plus Windows CI coverage for the
  portability workflow under Windows PowerShell 5.1 and PowerShell 7.

### Changed

- Removed the unused Bungie OAuth client-secret configuration and consistently
  model the application as a public OAuth client. Authorization-code grants send
  the public client ID without a `client_secret`; Bungie's access-only
  authorization is encrypted at rest and, after expiry, can be reconnected to
  the same membership without ending or rotating the Guardian Tracker browser
  session.

### Security

- Private workspace cloning and secret restoration now suppress Git tracing,
  remove all `OP_*` credentials from Git and transport-helper environments,
  evaluate the complete committed ignore-rule semantics, reject reparse-point
  paths, and require quoted Kubernetes `stringData` values before installing a
  plaintext target.

[Unreleased]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.216...HEAD
[1.18.216]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.215...v1.18.216
[1.18.215]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.214...v1.18.215
[1.18.214]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.213...v1.18.214
[1.18.213]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.212...v1.18.213
[1.18.212]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.211...v1.18.212
[1.18.211]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.210...v1.18.211
[1.18.210]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.209...v1.18.210
[1.18.209]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.208...v1.18.209
[1.18.208]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.207...v1.18.208
[1.18.207]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.206...v1.18.207
[1.18.206]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.205...v1.18.206
[1.18.205]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.204...v1.18.205
[1.18.204]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.203...v1.18.204
[1.18.203]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.202...v1.18.203
[1.18.202]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.201...v1.18.202
[1.18.201]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.200...v1.18.201
[1.18.200]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.199...v1.18.200
[1.18.199]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.198...v1.18.199
[1.18.198]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.197...v1.18.198
[1.18.197]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.196...v1.18.197
[1.18.196]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.195...v1.18.196
[1.18.195]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.194...v1.18.195
[1.18.194]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.193...v1.18.194
[1.18.193]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.192...v1.18.193
[1.18.192]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.191...v1.18.192
[1.18.191]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.190...v1.18.191
[1.18.190]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.189...v1.18.190
[1.18.189]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.188...v1.18.189
[1.18.188]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.187...v1.18.188
[1.18.187]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.186...v1.18.187
[1.18.186]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.185...v1.18.186
[1.18.185]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.184...v1.18.185
[1.18.184]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.183...v1.18.184
[1.18.183]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.182...v1.18.183
[1.18.182]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.181...v1.18.182
[1.18.181]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.180...v1.18.181
[1.18.180]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.179...v1.18.180
[1.18.179]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.178...v1.18.179
[1.18.178]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.177...v1.18.178
[1.18.177]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.176...v1.18.177
[1.18.176]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.175...v1.18.176
[1.18.175]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.174...v1.18.175
[1.18.174]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.173...v1.18.174
[1.18.173]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.172...v1.18.173
[1.18.172]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.171...v1.18.172
[1.18.171]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.170...v1.18.171
[1.18.170]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.169...v1.18.170
[1.18.169]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.168...v1.18.169
[1.18.168]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.167...v1.18.168
[1.18.167]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.166...v1.18.167
[1.18.166]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.165...v1.18.166
[1.18.165]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.164...v1.18.165
[1.18.164]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.163...v1.18.164
[1.18.163]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.162...v1.18.163
[1.18.162]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.161...v1.18.162
[1.18.161]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.160...v1.18.161
[1.18.160]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.159...v1.18.160
[1.18.159]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.158...v1.18.159
[1.18.158]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.157...v1.18.158
[1.18.157]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.156...v1.18.157
[1.18.156]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.155...v1.18.156
[1.18.155]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.154...v1.18.155
[1.18.154]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.153...v1.18.154
[1.18.153]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.152...v1.18.153
[1.18.152]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.151...v1.18.152
[1.18.151]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.150...v1.18.151
[1.18.150]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.149...v1.18.150
[1.18.149]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.148...v1.18.149
[1.18.148]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.147...v1.18.148
[1.18.147]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.146...v1.18.147
[1.18.146]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.145...v1.18.146
[1.18.145]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.144...v1.18.145
[1.18.144]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.143...v1.18.144
[1.18.143]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.142...v1.18.143
[1.18.142]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.141...v1.18.142
[1.18.141]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.140...v1.18.141
[1.18.140]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.139...v1.18.140
[1.18.139]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.138...v1.18.139
[1.18.138]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.137...v1.18.138
[1.18.137]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.136...v1.18.137
[1.18.136]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.135...v1.18.136
[1.18.135]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.134...v1.18.135
[1.18.134]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.133...v1.18.134
[1.18.133]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.132...v1.18.133
[1.18.132]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.131...v1.18.132
[1.18.131]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.130...v1.18.131
[1.18.130]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.129...v1.18.130
[1.18.129]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.128...v1.18.129
[1.18.128]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.127...v1.18.128
[1.18.127]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.126...v1.18.127
[1.18.126]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.125...v1.18.126
[1.18.125]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.124...v1.18.125
[1.18.124]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.123...v1.18.124
[1.18.123]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.122...v1.18.123
[1.18.122]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.121...v1.18.122
[1.18.121]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.120...v1.18.121
[1.18.120]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.119...v1.18.120
[1.18.119]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.118...v1.18.119
[1.18.118]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.117...v1.18.118
[1.18.117]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.116...v1.18.117
[1.18.116]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.115...v1.18.116
[1.18.115]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.114...v1.18.115
[1.18.114]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.113...v1.18.114
[1.18.113]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.112...v1.18.113
[1.18.112]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.111...v1.18.112
[1.18.111]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.110...v1.18.111
[1.18.110]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.109...v1.18.110
[1.18.109]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.108...v1.18.109
[1.18.108]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.107...v1.18.108
[1.18.107]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.106...v1.18.107
[1.18.106]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.105...v1.18.106
[1.18.105]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.104...v1.18.105
[1.18.104]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.103...v1.18.104
[1.18.103]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.102...v1.18.103
[1.18.102]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.101...v1.18.102
[1.18.101]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.100...v1.18.101
[1.18.100]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.99...v1.18.100
[1.18.99]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.98...v1.18.99
[1.18.98]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.97...v1.18.98
[1.18.97]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.96...v1.18.97
[1.18.96]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.95...v1.18.96
[1.18.95]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.94...v1.18.95
[1.18.94]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.93...v1.18.94
[1.18.93]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.92...v1.18.93
[1.18.92]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.91...v1.18.92
[1.18.91]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.90...v1.18.91
[1.18.90]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.89...v1.18.90
[1.18.89]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.88...v1.18.89
[1.18.88]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.87...v1.18.88
[1.18.87]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.86...v1.18.87
[1.18.86]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.85...v1.18.86
[1.18.85]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.84...v1.18.85
[1.18.84]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.83...v1.18.84
[1.18.83]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.82...v1.18.83
[1.18.82]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.81...v1.18.82
[1.18.81]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.80...v1.18.81
[1.18.80]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.79...v1.18.80
[1.18.79]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.78...v1.18.79
[1.18.78]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.77...v1.18.78
[1.18.77]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.76...v1.18.77
[1.18.76]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.75...v1.18.76
[1.18.75]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.74...v1.18.75
[1.18.74]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.73...v1.18.74
[1.18.73]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.72...v1.18.73
[1.18.72]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.71...v1.18.72
[1.18.71]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.70...v1.18.71
[1.18.70]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.69...v1.18.70
[1.18.69]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.68...v1.18.69
[1.18.68]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.67...v1.18.68
[1.18.67]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.66...v1.18.67
[1.18.66]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.65...v1.18.66
[1.18.65]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.64...v1.18.65
[1.18.64]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.63...v1.18.64
[1.18.63]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.62...v1.18.63
[1.18.62]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.61...v1.18.62
[1.18.61]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.60...v1.18.61
[1.18.60]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.59...v1.18.60
[1.18.59]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.58...v1.18.59
[1.18.58]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.57...v1.18.58
[1.18.57]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.56...v1.18.57
[1.18.56]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.55...v1.18.56
[1.18.55]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.54...v1.18.55
[1.18.54]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.53...v1.18.54
[1.18.53]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.52...v1.18.53
[1.18.52]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.51...v1.18.52
[1.18.51]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.50...v1.18.51
[1.18.50]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.49...v1.18.50
[1.18.49]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.48...v1.18.49
[1.18.48]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.47...v1.18.48
[1.18.47]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.46...v1.18.47
[1.18.46]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.45...v1.18.46
[1.18.45]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.44...v1.18.45
[1.18.44]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.43...v1.18.44
[1.18.43]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.42...v1.18.43
[1.18.42]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.41...v1.18.42
[1.18.41]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.40...v1.18.41
[1.18.40]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.39...v1.18.40
[1.18.39]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.38...v1.18.39
[1.18.38]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.37...v1.18.38
[1.18.37]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.36...v1.18.37
[1.18.36]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.35...v1.18.36
[1.18.35]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.34...v1.18.35
[1.18.34]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.33...v1.18.34
[1.18.33]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.32...v1.18.33
[1.18.32]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.31...v1.18.32
[1.18.31]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.30...v1.18.31
[1.18.30]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.29...v1.18.30
[1.18.29]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.28...v1.18.29
[1.18.28]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.27...v1.18.28
[1.18.27]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.26...v1.18.27
[1.18.26]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.25...v1.18.26
[1.18.25]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.24...v1.18.25
[1.18.24]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.23...v1.18.24
[1.18.23]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.22...v1.18.23
[1.18.22]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.21...v1.18.22
[1.18.21]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.20...v1.18.21
[1.18.20]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.19...v1.18.20
[1.18.19]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.18...v1.18.19
[1.18.18]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.17...v1.18.18
[1.18.17]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.16...v1.18.17
[1.18.16]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.15...v1.18.16
[1.18.15]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.14...v1.18.15
[1.18.14]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.13...v1.18.14
[1.18.13]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.12...v1.18.13
[1.18.12]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.11...v1.18.12
[1.18.11]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.10...v1.18.11
[1.18.10]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.9...v1.18.10
[1.18.9]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.8...v1.18.9
[1.18.8]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.7...v1.18.8
[1.18.7]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.6...v1.18.7
[1.18.6]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.5...v1.18.6
[1.18.5]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.4...v1.18.5
[1.18.4]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.3...v1.18.4
[1.18.3]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.2...v1.18.3
[1.18.2]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.1...v1.18.2
[1.18.1]: https://github.com/jwh3times/GuardianTracker/compare/v1.18.0...v1.18.1
[1.18.0]: https://github.com/jwh3times/GuardianTracker/compare/v1.17.3...v1.18.0
[1.17.3]: https://github.com/jwh3times/GuardianTracker/compare/v1.17.2...v1.17.3
[1.17.2]: https://github.com/jwh3times/GuardianTracker/compare/v1.17.1...v1.17.2
[1.17.1]: https://github.com/jwh3times/GuardianTracker/compare/v1.17.0...v1.17.1
[1.17.0]: https://github.com/jwh3times/GuardianTracker/compare/v1.16.1...v1.17.0
[1.16.1]: https://github.com/jwh3times/GuardianTracker/compare/v1.16.0...v1.16.1
[1.16.0]: https://github.com/jwh3times/GuardianTracker/compare/v1.15.0...v1.16.0
[1.15.0]: https://github.com/jwh3times/GuardianTracker/compare/v1.14.0...v1.15.0
[1.14.0]: https://github.com/jwh3times/GuardianTracker/compare/v1.13.2...v1.14.0
[1.13.2]: https://github.com/jwh3times/GuardianTracker/compare/v1.13.1...v1.13.2
[1.13.1]: https://github.com/jwh3times/GuardianTracker/compare/v1.13.0...v1.13.1
[1.13.0]: https://github.com/jwh3times/GuardianTracker/compare/v1.12.0...v1.13.0
[1.12.0]: https://github.com/jwh3times/GuardianTracker/compare/v1.11.0...v1.12.0
[1.11.0]: https://github.com/jwh3times/GuardianTracker/compare/v1.10.2...v1.11.0
[1.10.2]: https://github.com/jwh3times/GuardianTracker/compare/v1.10.1...v1.10.2
[1.10.1]: https://github.com/jwh3times/GuardianTracker/compare/v1.10.0...v1.10.1
[1.10.0]: https://github.com/jwh3times/GuardianTracker/compare/v1.9.0...v1.10.0
[1.9.0]: https://github.com/jwh3times/GuardianTracker/compare/v1.8.3...v1.9.0
[1.8.3]: https://github.com/jwh3times/GuardianTracker/compare/v1.8.2...v1.8.3
[1.8.2]: https://github.com/jwh3times/GuardianTracker/compare/v1.8.1...v1.8.2
[1.8.1]: https://github.com/jwh3times/GuardianTracker/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/jwh3times/GuardianTracker/compare/v1.7.7...v1.8.0
[1.7.7]: https://github.com/jwh3times/GuardianTracker/compare/v1.7.6...v1.7.7
[1.7.6]: https://github.com/jwh3times/GuardianTracker/compare/v1.7.5...v1.7.6
[1.7.5]: https://github.com/jwh3times/GuardianTracker/compare/v1.7.4...v1.7.5
[1.7.4]: https://github.com/jwh3times/GuardianTracker/compare/v1.7.3...v1.7.4
[1.7.3]: https://github.com/jwh3times/GuardianTracker/compare/v1.7.2...v1.7.3
[1.7.2]: https://github.com/jwh3times/GuardianTracker/compare/v1.7.1...v1.7.2
[1.7.1]: https://github.com/jwh3times/GuardianTracker/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/jwh3times/GuardianTracker/compare/v1.6.1...v1.7.0
[1.6.1]: https://github.com/jwh3times/GuardianTracker/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/jwh3times/GuardianTracker/compare/v1.5.6...v1.6.0
[1.5.6]: https://github.com/jwh3times/GuardianTracker/compare/v1.5.5...v1.5.6
[1.5.5]: https://github.com/jwh3times/GuardianTracker/compare/v1.5.4...v1.5.5
[1.5.4]: https://github.com/jwh3times/GuardianTracker/compare/v1.5.3...v1.5.4
[1.5.3]: https://github.com/jwh3times/GuardianTracker/compare/v1.5.2...v1.5.3
[1.5.2]: https://github.com/jwh3times/GuardianTracker/compare/v1.5.1...v1.5.2
[1.5.1]: https://github.com/jwh3times/GuardianTracker/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/jwh3times/GuardianTracker/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.60...v1.4.0
[1.3.60]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.59...v1.3.60
[1.3.59]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.58...v1.3.59
[1.3.58]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.57...v1.3.58
[1.3.57]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.56...v1.3.57
[1.3.56]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.55...v1.3.56
[1.3.55]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.54...v1.3.55
[1.3.54]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.53...v1.3.54
[1.3.53]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.52...v1.3.53
[1.3.52]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.51...v1.3.52
[1.3.51]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.50...v1.3.51
[1.3.50]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.49...v1.3.50
[1.3.49]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.48...v1.3.49
[1.3.48]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.47...v1.3.48
[1.3.47]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.46...v1.3.47
[1.3.46]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.45...v1.3.46
[1.3.45]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.44...v1.3.45
[1.3.44]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.43...v1.3.44
[1.3.43]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.42...v1.3.43
[1.3.42]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.41...v1.3.42
[1.3.41]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.40...v1.3.41
[1.3.40]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.39...v1.3.40
[1.3.39]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.38...v1.3.39
[1.3.38]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.37...v1.3.38
[1.3.37]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.36...v1.3.37
[1.3.36]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.35...v1.3.36
[1.3.35]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.34...v1.3.35
[1.3.34]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.33...v1.3.34
[1.3.33]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.32...v1.3.33
[1.3.32]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.31...v1.3.32
[1.3.31]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.30...v1.3.31
[1.3.30]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.29...v1.3.30
[1.3.29]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.28...v1.3.29
[1.3.28]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.27...v1.3.28
[1.3.27]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.26...v1.3.27
[1.3.26]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.25...v1.3.26
[1.3.25]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.24...v1.3.25
[1.3.24]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.23...v1.3.24
[1.3.23]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.22...v1.3.23
[1.3.22]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.21...v1.3.22
[1.3.21]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.20...v1.3.21
[1.3.20]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.19...v1.3.20
[1.3.19]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.18...v1.3.19
[1.3.18]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.17...v1.3.18
[1.3.17]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.16...v1.3.17
[1.3.16]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.15...v1.3.16
[1.3.15]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.14...v1.3.15
[1.3.14]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.13...v1.3.14
[1.3.13]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.12...v1.3.13
[1.3.12]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.11...v1.3.12
[1.3.11]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.10...v1.3.11
[1.3.10]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.9...v1.3.10
[1.3.9]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.8...v1.3.9
[1.3.8]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.7...v1.3.8
[1.3.7]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.6...v1.3.7
[1.3.6]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.5...v1.3.6
[1.3.5]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.4...v1.3.5
[1.3.4]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.3...v1.3.4
[1.3.3]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.2...v1.3.3
[1.3.2]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/jwh3times/GuardianTracker/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/jwh3times/GuardianTracker/compare/v1.2.16...v1.3.0
[1.2.16]: https://github.com/jwh3times/GuardianTracker/compare/v1.2.15...v1.2.16
[1.2.15]: https://github.com/jwh3times/GuardianTracker/compare/v1.2.14...v1.2.15
[1.2.14]: https://github.com/jwh3times/GuardianTracker/compare/v1.2.13...v1.2.14
[1.2.13]: https://github.com/jwh3times/GuardianTracker/compare/v1.2.12...v1.2.13
[1.2.12]: https://github.com/jwh3times/GuardianTracker/compare/v1.2.11...v1.2.12
[1.2.11]: https://github.com/jwh3times/GuardianTracker/compare/v1.2.10...v1.2.11
[1.2.10]: https://github.com/jwh3times/GuardianTracker/compare/v1.2.9...v1.2.10
[1.2.9]: https://github.com/jwh3times/GuardianTracker/compare/v1.2.8...v1.2.9
[1.2.8]: https://github.com/jwh3times/GuardianTracker/compare/v1.2.7...v1.2.8
[1.2.7]: https://github.com/jwh3times/GuardianTracker/compare/v1.2.6...v1.2.7
[1.2.6]: https://github.com/jwh3times/GuardianTracker/compare/v1.2.5...v1.2.6
[1.2.5]: https://github.com/jwh3times/GuardianTracker/compare/v1.2.4...v1.2.5
[1.2.4]: https://github.com/jwh3times/GuardianTracker/compare/v1.2.3...v1.2.4
[1.2.3]: https://github.com/jwh3times/GuardianTracker/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/jwh3times/GuardianTracker/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/jwh3times/GuardianTracker/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/jwh3times/GuardianTracker/compare/v1.1.2...v1.2.0
