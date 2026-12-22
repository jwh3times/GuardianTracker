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
