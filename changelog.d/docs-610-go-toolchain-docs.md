### Changed

- `docs/agents/merging.md` now says to re-run `go tool govulncheck ./...` after a
  standard-library fix moves the Go toolchain, and to fix any module advisory the
  new scan traces on the same branch. On #609, moving to go1.27.5 surfaced
  GO-2026-7051 in `golang.org/x/net`. The `golang` image fix in its Dependabot
  table and `docs/agents/dependabot.md` point to that step.

### Fixed

- The Go modules comment in `.github/dependabot.yml` no longer names Go 1.26.x. It
  points to `go.mod`'s `toolchain` line, which holds the release the API builds on.
