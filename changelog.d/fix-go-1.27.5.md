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
