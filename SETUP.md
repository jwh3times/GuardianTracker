# Setup Guide

Guardian Tracker is a local-first Destiny 2 companion app. It is designed for
development with Docker Compose, with Minikube kept as a deployment-manifest
validation path rather than production parity.

Production-specific infrastructure runbooks, cloud resource names, deployment
secrets, and incident notes belong under `private/`, which is gitignored.

## What You'll Need

- Docker Desktop for the recommended full-stack local environment.
- Go 1.26+ for backend development.
- The exact Node.js 26 patch in the root `.nvmrc` for frontend development.
  `frontend/package.json` accepts the Node 26 line only; CI and all three
  frontend Dockerfiles use the exact `.nvmrc` patch, and npm rejects other Node
  lines.
- A Bungie application for API and OAuth credentials.
- Minikube only if you need to validate the Kubernetes manifests.
- The 1Password CLI only if you are an authorized maintainer restoring the
  optional private workspace or its local secret files.

## 1. Get Bungie Credentials

Create an application at <https://www.bungie.net/en/Application> and record:

- API key
- OAuth client ID (a public client identifier)

Guardian Tracker uses Bungie's public OAuth-client flow. It does not require or
send a Bungie client secret. Bungie public clients receive an expiring access
token and no refresh token; when it expires, the app asks the still-authenticated
user to reconnect Bungie.

Start and finish authorization in the same browser within ten minutes; completion
may use another tab in that browser. The API stores the transaction in an
HttpOnly cookie, so starting another login or reconnect replaces the previous
pending flow. If a flow expires or was replaced, start again from the app.

For local development, set the redirect URI to:

```text
http://localhost:5273/auth/callback
```

If you use a public HTTPS tunnel for OAuth testing, add that tunnel callback URL
to the Bungie application too, then update the local environment values to match.

When sign-in starts on `http://localhost:5273` but Bungie redirects to the tunnel,
also set `VITE_OAUTH_COMPLETION_ORIGIN=http://localhost:5273`:

- For the Docker frontend, put it in the **root** `.env` and rebuild with
  `docker compose up -d --build frontend`. It reaches the build only as a build
  argument; the Docker frontend never reads `frontend/.env.local`, which the build
  context excludes, so a value there is silently ignored.
- For the Vite dev server (`npm start`), put it in `frontend/.env.local`.

Only a loopback origin (`localhost`, `127.0.0.1`, or `[::1]`) is accepted. The
callback page then forwards itself to that origin before completing. Without it, completion would run on the tunnel origin, where the
browser withholds the API's `SameSite=Lax` transaction cookie from the cross-site
request and sign-in fails with "Invalid or expired state".

## Optional: Restore a Private Workspace

Public-only contributors can skip this section. The application, tests, and
normal `setup.ps1` flow do not require private access.

Authorized maintainers can restore the ignored `private/` repository from a
credential-free URL entered at a secure prompt:

```powershell
./scripts/bootstrap-private-workspace.ps1 -PrivateFromPrompt
```

Or resolve the URL through the maintainer's machine-local 1Password reference:

```powershell
./scripts/bootstrap-private-workspace.ps1 -PrivateFromOnePassword
```

For a new Git worktree, `npm run bootstrap:private` uses the Node helper and can
reuse the main checkout's protected reference file. It stages a new clone before
installing it, preserves an existing clone, and reports value-free errors without
forwarding raw Git/1Password diagnostics. Its exact path checks and command-line
privacy limits are documented in
[Node bootstrap safety and diagnostics](./docs/maintainers/workspace-recovery.md#node-bootstrap-safety-and-diagnostics).

Restore approved local configuration before `setup.ps1`; both helpers preserve
existing files:

```powershell
./scripts/restore-private-secrets.ps1
./setup.ps1
```

The complete value-free recovery, verification, worktree, and backup handoff is
in [Maintainer Workspace Recovery](./docs/maintainers/workspace-recovery.md).

## 2. Create Environment Files

Run the helper from the repository root:

```powershell
./setup.ps1
```

The helper creates only missing files and never overwrites existing ones. If you
used the optional private restoration workflow, restore secret files first and
then run this helper to create any remaining files from public examples.

Or copy the templates manually:

```powershell
cp .env.example .env
cp backend/api-service/.env.example backend/api-service/.env
cp frontend/.env.example frontend/.env.local
cp k8s/api-service-secret.yaml.example k8s/api-service-secret.yaml
```

Fill in the required runtime values:

| Variable               | Purpose                                                         |
| ---------------------- | --------------------------------------------------------------- |
| `BUNGIE_API_KEY`       | Bungie API key                                                  |
| `BUNGIE_CLIENT_ID`     | Public Bungie OAuth client identifier; no client secret is used |
| `JWT_SECRET`           | 32+ character signing secret                                    |
| `DATABASE_URL`         | Postgres connection string; Compose sets this for the container |
| `TOKEN_ENCRYPTION_KEY` | 32-byte base64 AES-256-GCM key for stored Bungie authorization  |

Set the required runtime mode. Keep the current key version explicit in new
environment files; it defaults to `1` only to preserve existing version-1 rows:

| Variable                       | Purpose                                                                                                  |
| ------------------------------ | -------------------------------------------------------------------------------------------------------- |
| `GO_ENV`                       | Exactly `development` or `production`; there is no implicit default                                      |
| `TOKEN_ENCRYPTION_KEY_VERSION` | Positive `SMALLINT` version for the current encryption key (start at `1`; omitted value defaults to `1`) |

Optional values:

| Variable                                | Purpose                                                                        |
| --------------------------------------- | ------------------------------------------------------------------------------ |
| `TOKEN_ENCRYPTION_KEY_PREVIOUS`         | Previous encryption key during key rotation                                    |
| `TOKEN_ENCRYPTION_KEY_PREVIOUS_VERSION` | Exact positive version for the previous encryption key; set only with that key |
| `ADMIN_MEMBERSHIP_IDS`                  | Comma-separated Bungie membership IDs pinned to admin at login                 |
| `CORS_ALLOWED_ORIGINS`                  | Explicit browser origins allowed to call the API                               |
| `JWT_ACCESS_TTL`                        | Access-token lifetime as a Go duration (default `30m`)                         |
| `CACHE_TTL_RECORDS`                     | Records cache lifetime as a Go duration (default `10m`)                        |
| `DB_MAX_CONNS`                          | Maximum PostgreSQL pool connections (default `4`)                              |
| `LOG_LEVEL`                             | `debug`, `info`, `warn`, or `error`; defaults to `info`                        |
| `LOG_FORMAT`                            | `text` or `json`; defaults to `text` in development and `json` in production   |

Docker Compose passes the API only the variables named in its `environment`
list, so the root `.env` cannot set `JWT_ACCESS_TTL` (fixed at `30m` there and
in the Minikube ConfigMap), `CACHE_TTL_RECORDS`, or `DB_MAX_CONNS`. Set those in
`backend/api-service/.env` when running the API with `go run`.

Do not commit `.env`, generated secrets, manifest databases, cloud credentials, or
production runbooks.

See [SECURITY.md](./SECURITY.md#token-encryption-key-rotation) before rotating an
encryption key. The key and its version must move together.

Invalid `LOG_LEVEL` or `LOG_FORMAT` values fail startup. Application logs carry
a server-generated request UUID and use route templates rather than raw URLs.
They do not record query strings, request/response bodies, authorization
headers, User-Agent values, or routine client IPs. Security audit rows remain a
separate Postgres trail with the exact identifiers needed for forensics.

### Production PostgreSQL TLS

Local Compose and test connection strings use `sslmode=disable` for development.
For a production database, use `verify-full` with the provider's intended DNS
hostname and approved CA bundle. Value-free example:

```text
postgres://DB_USER:URL_ENCODED_PASSWORD@db.example:5432/DB_NAME?sslmode=verify-full&sslrootcert=/run/certs/postgres-ca.pem
```

Replace the placeholders, including `db.example`, with the selected provider's
settings. The hostname must match a DNS Subject Alternative Name in the server
certificate. Percent-encode credentials and any reserved characters in URI
components, including the CA path query value when necessary. `sslrootcert` must
be an absolute path inside the API runtime, not merely a path on the host. Mount
the approved CA file read-only and ensure the API runtime user can read it;
`.dockerignore` excludes local certificates from image build inputs.

The API honors the supplied pgx DSN and does not enforce this TLS mode. Verify
certificate trust and hostname matching before deployment; `sslmode=require`
alone is insufficient for the production identity-verification policy. Any
provider-specific equivalent must have documented, validated server identity
verification. No production provider is selected by this guide. See
[PostgreSQL's SSL guidance](https://www.postgresql.org/docs/current/libpq-ssl.html).

Run the driver regression from `backend/api-service/`:

```powershell
go test ./db -run TestPostgresVerifyFullAuthenticatesServer
```

It uses ephemeral loopback TLS fixtures and does not validate a deployed
provider. Before production, verify the actual endpoint, hostname, and trust
chain in staging using the intended API runtime configuration.

## 3. Run the Full Stack

Docker Compose is the default path for local development:

```powershell
docker compose up --build
```

The checked-in example sets `GO_ENV=development` explicitly. Compose refuses to
render the API service when `GO_ENV` is missing, preventing an accidental
implicit degraded-mode startup.

Application `.dockerignore` policies exclude local environment variants, keys,
certificates, database files, logs, caches, and build/test artifacts recursively.
The runtime `data/` directory is excluded only at the context root, preserving
nested source modules named `data`.
Each context retains only its root `.env.example` template from the environment
file family. Compose passes API settings through its runtime `environment`
configuration. Local frontend environment files do not configure the built nginx
image; Vite configuration is public build-time input. The image build reads no
`frontend/.env*` file: its one build-time input is the
`VITE_OAUTH_COMPLETION_ORIGIN` build argument Compose passes from the root
`.env`, and everything else uses the checked-in source defaults.

Open:

- Frontend: <http://localhost:5273>
- API: <http://localhost:8081>
- pgAdmin: <http://localhost:5150>

On first startup, the API downloads the Destiny 2 manifest SQLite database. A
matching search-index snapshot is restored when available; collections and other
manifest-dependent surfaces can still return warming responses during a new
manifest download or rebuild.

Stop the stack without deleting data:

```powershell
docker compose down
```

Stop and remove local volumes:

```powershell
docker compose down -v
```

### Refreshing pinned container images

Image tags and reviewed digests are owned by the Dockerfiles, Compose file, and
workflows. Dependabot and repository policy tests keep coupled declarations
aligned; documentation intentionally does not cache their versions. Maintainers
changing a pin should follow the authored Docker agent guide and run the
repository policy suite (`npm run test:policy`) before rebuilding with `--pull --no-cache`.
The policy suite compares versions and tags only; for the frontend `node` and
Playwright pins and the `golang` builder pin, `npm run sync:image-pins -- --check`
also checks digests.

A tag plus digest selects the exact image contents adopted in review. Daily
Dependabot checks still propose newer releases, so these pins support frequent
updates. To review a rebuild published under the same tag, run
`docker buildx imagetools inspect <image:tag>` and use the multi-platform index
digest when updating the pin. Base-image pins do not freeze packages downloaded
by `apk` during a build or guarantee identical application build output.

## 4. Run Individual Services

Use this path when you are actively editing one service and want faster feedback.

```powershell
# Terminal 1 - API service
cd backend/api-service
go run .

# Terminal 2 - frontend
cd frontend
npm start
```

The Vite dev server runs on `:5273` and proxies API calls to `:8081`.

## 5. Validate Kubernetes Manifests

The `k8s/` path is for local Minikube validation. It intentionally runs in
development mode without production Postgres parity.

Before the first startup, run `setup.ps1` or copy the committed value-free
`k8s/api-service-secret.yaml.example` to the ignored
`k8s/api-service-secret.yaml`, then replace its placeholders. Authorized
maintainers can instead restore the `k8s` target through the private workspace
workflow above. The startup script applies this file and cannot complete without
it; see [k8s/README.md](./k8s/README.md#prepare-the-local-secret-manifest).

```powershell
cd k8s
./startup.ps1
```

The startup script starts Minikube with the Docker runtime when no cluster is
running, and stops if an existing profile was created with another runtime
(Minikube v1.39 creates new clusters with containerd by default); see
[k8s/README.md → Troubleshooting](./k8s/README.md#troubleshooting). It rebuilds
both application images with `--pull --no-cache` in Minikube's Docker daemon. If
applying a Deployment did not change its pod
template, the script restarts it so a reused local tag cannot leave old pods
running. Newly created deployments and pod-template changes already consume the
rebuilt images and are not restarted a second time.

When the rollout completes, the script forwards both the frontend
(<http://localhost:5273>) and the API (<http://localhost:8081>) to the local
machine. The browser calls the API directly at `http://localhost:8081`, so both
forwards must stay running.

See [k8s/README.md](./k8s/README.md) for script details and troubleshooting.

## Ports

Host ports are offset so the stack can run beside other local projects.
Container ports stay fixed. Guardian Tracker's host-port allocation is slot 1
of a shared scheme (Vite dev and preview `5273`, with `4273` reserved;
Postgres `5532`/`5533`/`5534`; pgAdmin `5150`; API `8081`), plus the fixed
port `8090` and the private block `41100`–`41199`: any new local port (a stub,
inspector, or extra service) takes the lowest unused number there. On the
maintainer's Windows machine the map of every local project's ports is
`C:\dev\PORTS.md`.

| Service               | Internal | Host / exposed | Defined in                                                                                     |
| --------------------- | -------- | -------------- | ---------------------------------------------------------------------------------------------- |
| Frontend dev (Vite)   | `5273`   | `5273`         | `frontend/vite.config.ts` (`strictPort`), `frontend/Dockerfile.dev`                            |
| Frontend preview      | —        | `5273`         | `frontend/vite.config.ts` (`strictPort`); shares the OAuth/CORS origin, so `4273` stays unused |
| Frontend prod (nginx) | `8080`   | `5273`         | `frontend/nginx.conf`, `frontend/Dockerfile`, `docker-compose.yml`                             |
| API service           | `8081`   | `8081`         | `backend/api-service/config/config.go`, `backend/api-service/Dockerfile`, `docker-compose.yml` |
| Postgres              | `5432`   | `5532`         | `docker-compose.yml`, `.env.example`                                                           |
| pgAdmin               | `80`     | `5150`         | `docker-compose.yml`, `.env.example`                                                           |
| Test Postgres         | `5432`   | `5533`         | `docker-compose.yml`, `.env.example`, `backend/api-service/test-local.ps1`                     |
| E2E Postgres          | `5432`   | `5534`         | `docker-compose.yml`, `.env.example`                                                           |
| Fake Bungie (e2e)     | —        | `8090`         | `backend/api-service/internal/e2efixture/server.go`, `frontend/playwright.config.ts`           |

Vite fails on a busy port instead of moving to the next one, because the OAuth
redirect and CORS origin only accept `5273`. A local `.env` may still carry
`REDIS_PORT=6379`, but no service uses Redis; if one is ever added, publish it
from the private block (for example `41100`), not on `6379`.

Compose mappings:

```text
postgres        127.0.0.1:${POSTGRES_PORT:-5532}      -> 5432
pgadmin         127.0.0.1:${PGADMIN_PORT:-5150}       -> 80
api-service     ${API_SERVICE_PORT:-8081}   -> 8081
frontend        ${FRONTEND_PORT:-5273}      -> 8080
test-postgres   127.0.0.1:${TEST_POSTGRES_PORT:-5533} -> 5432
e2e-postgres    127.0.0.1:${E2E_POSTGRES_PORT:-5534}  -> 5432
```

Postgres, pgAdmin, and both disposable test databases bind only to loopback. The
frontend and API remain reachable on the configured host interfaces for local
browser and tunnel workflows. `e2e-postgres` has no data volume; it mounts the
normal database initializer read-only and resets when its container is removed.

Minikube mappings:

| Object                     | Port                            | Notes                                  |
| -------------------------- | ------------------------------- | -------------------------------------- |
| api-service Deployment     | `containerPort 8081`            | liveness `/health`, readiness `/ready` |
| api-service Service        | `8081 -> 8081`                  | `ClusterIP`                            |
| frontend Deployment        | `containerPort 8080`            | nginx                                  |
| frontend Service           | `80 -> 8080`                    | `NodePort`                             |
| `startup.ps1` port-forward | `localhost:5273 -> frontend:80` | local browser access                   |
| `startup.ps1` port-forward | `localhost:8081 -> api-service` | API calls from the browser             |

## Tests and Checks

Windows workspace portability (from the repository root):

```powershell
npm run test:workspace-portability
```

This exercises the bootstrap, secret-restoration, and status helpers, and
`k8s/startup.ps1`'s Minikube start-up against fake `minikube`, `docker`, and
`kubectl` executables, with local fixtures. CI runs the same suite on Windows
PowerShell 5.1 and PowerShell 7.

Repository policy tests and agent-config checks (repository root), the same
commands the `Format Check` CI job runs:

```powershell
npm run test:policy
npm run sync:agents:check
npm run lint:agents
```

Docker build context isolation (repository root; requires Docker with Buildx and
a running builder):

```powershell
npm run test:docker-context
```

This copies the two ignore policies into temporary synthetic contexts and checks
Docker's actual `COPY` result for excluded artifacts and retained build inputs.
It neither reads local environment files nor builds application images. The
`Build Docker Images` CI job runs it before application builds.

Backend:

```powershell
cd backend/api-service
go test ./...
go vet ./...
./test-local.ps1
```

Staticcheck, from `backend/api-service/` in a POSIX shell:

```bash
GOTOOLCHAIN=go1.27.4 go run honnef.co/go/tools/cmd/staticcheck@2026.2.2 ./...
```

The `VAR=value command` prefix is POSIX shell syntax. In PowerShell, set
`$env:GOTOOLCHAIN` to the same value first, then run the command without the
prefix.

`GOTOOLCHAIN` is not optional. Staticcheck 2026.2.2 is built by whatever Go is
active, and on a toolchain newer than the pin it cannot decode the standard
library's export data — so it fails during loading and analyzes nothing. The
errors all name stdlib packages rather than project code, and empty output
afterwards reads exactly like a clean run. `go.mod`'s `toolchain` directive is a
floor, not a pin, so it does not prevent this. The pinned value is the Go
release `backend/api-service/go.mod` names, the same one CI installs and the
`golang` builder image compiles with. To move Go, run
`go mod edit -toolchain=go<X.Y.Z>` in `backend/api-service/`, then
`npm run sync:image-pins` from the repo root, which rewrites this command, the
builder image and its digest, then `npm run sync:agents` to regenerate the Codex
agent mirror; `npm run test:go-toolchain-policy` fails if any copy drifts.

Frontend:

```powershell
cd frontend
npm test
npm run type-check
npm run lint
npm run format:check
```

Browser quality gates:

```powershell
docker compose stop frontend api-service
docker compose --profile e2e up -d --wait e2e-postgres
$env:E2E_FIXED_TIME="2026-07-18T18:00:00Z" # deterministic Saturday/Xur fixture
cd frontend
npm run e2e
npm run e2e:visual
```

The browser suite owns its fake Bungie service, API, and Vite processes. Stop any
Compose frontend/API containers first so Playwright cannot silently reuse them.
See [frontend/README.md](./frontend/README.md#browser-tests) for installation,
cleanup, evidence, and Linux-only visual-baseline procedures.

`./test-local.ps1` starts the test Postgres service on `:5533`, enables cgo for
SQLite-backed manifest tests, and runs the Go coverage path that most closely
matches CI.

## Deployment Notes

This repository currently validates Docker images in CI but does not publish or
deploy them. Azure and production deployment planning belongs in private
operations notes until a deployment path is accepted and implemented.
