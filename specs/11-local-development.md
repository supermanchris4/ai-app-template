# Local development

This file describes how the application runs on a developer's machine. Developers work in WSL with Docker Engine, with the repository cloned into the WSL Linux filesystem (Standard ADR-0011). Workstation setup is in the developer setup guide in the AI application standard.

Local development needs no real secret. Sign-in uses the local mock identity provider, and AWS access, where needed, uses the developer's own single sign-on session.

## Files

| File | Contents |
|---|---|
| `infra/local/docker-compose.yml` | The local services |
| `infra/local/.env.example` | Local settings, copied to `infra/local/.env` (which git ignores) |
| `infra/local/ca-certificates.crt` | A copy of the developer's certificate bundle for image builds (which git ignores) |
| `infra/local/postgres-init/` | SQL run when the database volume is first created |
| `infra/local/mock-idp.json` | The application's permissions, roles and synthetic people, for the local mock identity provider |
| `infra/local/README.md` | The commands below |
| `apps/web/scripts/check-port.mjs` | The port check the web interface's `dev` and `preview` scripts run first |

## Services

All services join one bridge network, `local_net`. The application prefix (`app` in the template) is replaced with the application's short name when a repository is created from the template, and is used for container names and the database name.

| Service | Purpose | Image or build | Host port | Starts after |
|---|---|---|---|---|
| `postgres` | Local database | PostgreSQL image at the version the RDS instance uses, pinned by digest | `127.0.0.1:5432` | |
| `mock-idp` | Stands in for the internal and external issuers | The platform's released mock identity provider image, pinned by version and digest ([10-architecture.md](10-architecture.md#platform-packages)) | `127.0.0.1:9000` | |
| `api` | The API, with its source mounted read-only and auto-reload. `WATCHFILES_FORCE_POLLING` is `false`, and an anonymous volume hides the mounted `apps/api/.venv` (the image uses its own) | Built from `apps/api/Dockerfile` | `127.0.0.1:8000` | `postgres` and `mock-idp` healthy |
| `migrate` | Applies migrations (`alembic upgrade head`), then exits. In the `tools` profile, so it runs only on request. `DATABASE_STATEMENT_TIMEOUT_SECONDS` is `0`, as in its deployed task. | Same as `api` | | `postgres` healthy |

The reloader watches the mounted source through inotify, which works because the source is in the WSL Linux filesystem. Without `WATCHFILES_FORCE_POLLING=false` it polls instead, because `watchfiles` assumes polling on any WSL kernel, and polling the thousands of files in a mounted `.venv` can keep a third of a CPU core busy while idle.

Each port is published on the loopback address only, as `127.0.0.1:<port>:<port>`. A bare `<port>:<port>` publishes on every interface, and under WSL that can open the port on every network interface of the Windows host.

The web interface is not containerised locally. It runs on the Vite development server (`npm --prefix apps/web run dev`) at `http://localhost:5173`, which proxies `/api` to `http://localhost:8000`. The browser therefore reaches the web interface and the API on one address, as it does through CloudFront, and the session cookie works the same way.

The development and preview servers bind `localhost` explicitly (`host: "localhost"`) and never all interfaces (`host: true` or `--host`). Under WSL, an all-interfaces bind opens the port on every network interface of the Windows host.

The `dev` and `preview` scripts first run a port check, `apps/web/scripts/check-port.mjs`, which tries to bind `localhost:5173` and releases it at once:

- If the bind succeeds, the server starts.
- If a process listens on the port (`ss -ltn 'sport = :5173'` shows it), the check fails at once and says so.
- If nothing listens but the bind fails, the check prints the attempt and tries again every 10 seconds, up to 30 tries. This is a WSL networking fault that clears on its own within a few minutes. If the port is still blocked after the last try, the check fails with an error that names the fault and points to the developer setup guide in the AI application standard. `CHECK_PORT_TRIES` and `CHECK_PORT_INTERVAL_SECONDS` override the 30 tries and 10 seconds.
- If `ss` cannot be run, the check fails at once as if a process held the port.

**Postgres.** Data is kept in the named volume `pg_data`. The health check uses `pg_isready`. The scripts in `postgres-init/` create the same two users as the deployed database: `app_migrator`, which owns the schema, and `app_runtime`, which can read and write data but cannot change the schema. Their passwords are throwaway values from `.env`. The scripts also create the test database `app_test`, owned by `app_migrator`, as the pull request checks do. The API tests rebuild its schema on each run.

**API.** Runs with `APP_ENVIRONMENT=local` and `APP_PUBLIC_URL=http://localhost:5173`, connecting as `app_runtime` with `DATABASE_SSL_MODE=disable`. The health check calls `/api/health`.

**Migrate.** Connects as `app_migrator`, the same split as the deployed migration task.

### Image builds

Where the developer's network inspects encrypted traffic, re-signing it with its own root certificate, the images built locally download packages through it. `docker-compose.yml` defines a secret, `corporate_ca`, from `./ca-certificates.crt`, and the `api` build uses it. The Dockerfile mounts it as [20-api-scaffold.md](20-api-scaffold.md#container-image) describes. The file is a copy of the machine's certificate bundle, `/etc/ssl/certs/ca-certificates.crt`, which holds the network's root as well as the public ones after the developer setup guide's certificate step. It must be a copy rather than a link, because Compose builds read only files inside the project unless granted wider access. Where the network does not inspect traffic, the copy holds only the public roots and changes nothing. Every build needs the file, so the script that starts the end-to-end tests' stack copies `/etc/ssl/certs/ca-certificates.crt` there when it is missing; a fresh machine, such as a CI runner, then needs no step.

## Local mock identity provider

The mock identity provider is a small OpenID Connect provider that stands in for both the internal issuer and the external issuer. The platform releases it as an image ([10-architecture.md](10-architecture.md#platform-packages)). Its README in `ai-app-platform` (`packages/mock-idp`) gives its settings. The API signs people in and validates tokens against it through the same code as in deployed environments, and the web interface has no local-only sign-in path.

- It serves two issuers: `http://mock-idp:9000/internal` for internal users and `http://mock-idp:9000/external` for external users. An application with no external users uses only the first. Each has its own discovery document, signing keys, authorisation endpoint and token endpoint.
- **The tenant.** Every token carries a tenant ID in `tid`, as Entra ID's do: `MOCK_IDP_TENANT_ID`, a GUID. Each issuer is also served at `/{issuer}/{tenant}/v2.0`, for example `http://mock-idp:9000/internal/{tenant}/v2.0`, whose discovery document names that address as its issuer, as Entra ID's `https://login.microsoftonline.com/{tenant}/v2.0` does. A new application's `AUTH_INTERNAL_METADATA_URL` uses that form; the address without the tenant still works, with the issuer it had before, but the API then trusts only the tenant address's issuer.
- **Where the tenant is set.** `MOCK_IDP_TENANT_ID` is a local setting in each instance's env file ([Local settings](#local-settings)), with the mock's made-up default. Compose passes it to `mock-idp` and builds the metadata URLs from it, refusing to start without it (`${MOCK_IDP_TENANT_ID:?…}`). The provider shows its tenant only in the paths it serves and in the tokens it signs, so anything outside Compose that calls it, such as end-to-end test setup, a sample-data loader or a token request in a README, reads the tenant from the instance's env file, the same file it reads the ports from, and calls the tenant address. None keeps its own copy of the GUID.
- It generates new RSA key pairs each time it starts. No key is stored on disk or in the repository.
- **The application's permissions, roles and people.** The image holds none of an application's permissions, roles or people. It reads them at start-up from the JSON file named by `MOCK_IDP_CONFIG`, which Compose mounts read-only from `infra/local/mock-idp.json`, and refuses to start without it or if it does not make sense. The file holds:
  - `internal_permissions`, `external_permissions` and `system_permissions`, as defined in [50-auth.md](50-auth.md#application-permissions). System permissions are for test tokens only.
  - `roles`, each with a `name`, the `issuer` its people sign in through and its `permissions`, as defined in the [Application roles](50-auth.md#application-roles) table. A role is the local stand-in for the identity provider's group, and each role in the table is defined in the file in the same change.
  - `people`, each a synthetic person with an `oid`, a `name`, an `issuer` and the `roles` they hold. People are synthetic, never real.
- **What a token carries.** A person's token carries every permission of each of their roles in the `roles` claim, as Entra ID does for a group's members. The provider refuses a role or person that holds another issuer's permissions or roles, as the separate registrations would.
- **Signing in.** Its authorisation page, reached by the browser at `http://localhost:9000`, shows that issuer's synthetic people and roles. Choosing a person, and optionally ticking roles to replace theirs for that sign-in, completes the authorisation code flow back to the API. The discovery documents give the browser-facing address for the authorisation page and the container address for the token endpoint.
- **Bearer tokens.** `POST /{issuer}/{tenant}/v2.0/test-token` returns a signed access token for the subject, permissions and token type in the request body, holding only that issuer's and system permissions, for calling the API directly as a system or as a consumer acting for an external user would. A delegated token includes the `scp` claim with `access_as_user`; an app-only token has no `scp`.
- It accepts any client authentication, so no certificate is needed locally.
- It is never deployed. The API refuses to start outside `local` with an issuer that is not on HTTPS at an allowed host ([20-api-scaffold.md](20-api-scaffold.md#settings)).

**Tests.** Automated tests use their own test key pair and session helper ([20-api-scaffold.md](20-api-scaffold.md#tests)).

## Local settings

`infra/local/.env.example` lists every local setting with a safe default. It holds only non-secret settings and throwaway values for the local containers. It never holds a real password, key or token, and nothing in it works outside the developer's machine.

| Setting | Default |
|---|---|
| `APP_PREFIX` | `app` |
| `POSTGRES_PORT` | `5432` |
| `POSTGRES_DB` | `app` |
| `POSTGRES_PASSWORD` | `local-only-postgres` |
| `APP_MIGRATOR_PASSWORD` | `local-only-migrator` |
| `APP_RUNTIME_PASSWORD` | `local-only-runtime` |
| `API_PORT` | `8000` |
| `MOCK_IDP_PORT` | `9000` |
| `MOCK_IDP_TENANT_ID` | `00000000-0000-4000-8000-00000000a11c`, the mock identity provider's made-up default; read by Compose and by local tools that call the provider |
| `AUTH_INTERNAL_CLIENT_ID` | `local-internal-app` |
| `AUTH_EXTERNAL_CLIENT_ID` | `local-external-app` |
| `LOG_LEVEL` | `INFO` |
| `TEST_DATABASE_URL` | `postgresql+psycopg://app_migrator:local-only-migrator@localhost:5432/app_test`, read by the API tests to rebuild the schema |
| `TEST_RUNTIME_DATABASE_URL` | `postgresql+psycopg://app_runtime:local-only-runtime@localhost:5432/app_test`, read by the API tests to run as the API does |

The API's own settings in Compose (`AUTH_INTERNAL_METADATA_URL`, `AUTH_EXTERNAL_METADATA_URL`, `DATABASE_HOST` and the rest) are set in `docker-compose.yml` from these values. A new required setting is added here and to [20-api-scaffold.md](20-api-scaffold.md#settings) in the same change.

The web interface needs no local settings; `apps/web/public/config.json` names the environment as `local`.

## Commands

Every command runs from the repository root without changing directory, using `uv run --directory apps/api` and `npm --prefix apps/web`. `infra/local/README.md` lists the same commands, and every README uses the same forms.

| Task | Command |
|---|---|
| Create local settings (once) | `cp infra/local/.env.example infra/local/.env` |
| Copy the certificate bundle (once, and again after the machine's certificates change) | `cp /etc/ssl/certs/ca-certificates.crt infra/local/ca-certificates.crt` |
| Start the database, identity provider and API | `docker compose -f infra/local/docker-compose.yml --env-file infra/local/.env up -d postgres mock-idp api` |
| Apply migrations | `docker compose -f infra/local/docker-compose.yml --env-file infra/local/.env --profile tools run --rm migrate` |
| Start the web interface | `npm --prefix apps/web run dev` |
| Show container health | `docker compose -f infra/local/docker-compose.yml ps` |
| Lint the API | `uv run --directory apps/api ruff check .` |
| Check the API's formatting | `uv run --directory apps/api ruff format --check .` |
| Type check the API | `uv run --directory apps/api pyright` |
| Run the API tests | `set -a && . infra/local/.env && set +a && uv run --directory apps/api pytest --cov` |
| Lint the web interface | `npm --prefix apps/web run lint` |
| Type check the web interface | `npm --prefix apps/web run typecheck` |
| Run the web interface's unit tests | `npm --prefix apps/web test` |
| Run the end-to-end tests | `npm --prefix apps/web exec playwright test` |
| Run the code scan, the pull request's Security / Code check | ``rules="$(uv run --directory apps/api python -c 'from ai_app_platform.semgrep import RULES; print(RULES)')"`` then ``docker run --rm --volume "$PWD:/src:ro" --volume "$rules:/platform-rules:ro" --workdir /src "$SEMGREP_IMAGE" semgrep scan --config p/default --config /platform-rules --metrics=off --error``, with `SEMGREP_IMAGE` the Semgrep image the platform's `security-checks` workflow pins at the release `ci.yml` calls |
| Stop | `docker compose -f infra/local/docker-compose.yml --env-file infra/local/.env down` |
| Reset the database (deletes local data) | `docker compose -f infra/local/docker-compose.yml --env-file infra/local/.env down -v` |

Before a change is reported done, the lint, formatting, type checks, tests and code scan above pass locally, so the pull request checks find nothing that could have been found first.

## Checking that tests catch a removed rule

Before a change is reported done, each rule is removed or broken in turn and its tests are seen to fail ([99-generation-rules.md](99-generation-rules.md#review-checklist)). The removals are listed in a TOML file, each with the text it replaces, what it becomes and the tests that should then fail. The API platform package's tool runs them from the repository root, with the local PostgreSQL running: `uv run --project apps/api python -m ai_app_platform.rule_removal REMOVALS.toml`. The module's description gives the file's format. The list belongs to the change being checked and is not kept in the repository. The tool runs each removal as follows. A removal checked by hand follows the same steps:

- **In a separate worktree, never in the working copy.** `git worktree add --detach ../{app}-removals` checks out a second copy of the repository beside the first, so a run that stops part-way cannot leave a file the developer is working on broken. A worktree holds only the files git tracks, so every ignored file the setup needs is copied across before its own `uv sync --directory apps/api`. `infra/local/.env` is always copied, and the removals file lists any others under `copy`. The web interface's installed packages, `apps/web/node_modules`, are linked rather than copied and are left out of what is staged. Remove the worktree afterwards with `git worktree remove --force ../{app}-removals`. Nothing is committed in it.
- **Bring the change across and stage it.** A new worktree holds the last commit, not the change being checked, so the change is brought across with `git diff HEAD --binary | git -C ../{app}-removals apply --binary`, and any new file git does not yet track is copied. The change is then staged in the worktree (`git -C ../{app}-removals add -A`), so a removal left behind shows as an unstaged change and `git restore` undoes it.
- **Each set of tests passes first, unbroken.** A test that already fails proves nothing, so a run whose tests fail before any removal stops.
- **One removal at a time.** Each test session rebuilds the test database's schema, so two runs at once drop each other's tables.
- **Check the broken file first.** A broken file that is not valid Python proves nothing. Run `uv run --directory apps/api ruff check --select F821,F822,F823` on it, with its path relative to `apps/api`, and report an undefined name as an invalid removal rather than a caught one, because a `NameError` fails the tests for the wrong reason.
- **Run pytest directly, in its own process group.** Start `apps/api/.venv/bin/pytest` rather than `uv run pytest`, with `apps/api` as its working directory and the local settings loaded, and kill the whole group on a timeout. Killing `uv run` leaves pytest running and holding the test database, so every later run blocks. A removal in `apps/web` runs its tests with Vitest in the same way.
- **Give each run a timeout of about three minutes, and count a timeout as a survivor.** A timeout means a test can loop rather than fail.
- **Restore each file in a `finally`.** Before reporting the results, and after any interrupted run, check that `git -C ../{app}-removals diff` shows no change, so no removal is left behind.
- **Name an expected survivor's reason.** A lock kept only for the lock order survives its removal ([99-generation-rules.md](99-generation-rules.md#concurrency)), so its entry gives `expected` with the ordering rule and is reported as an expected survivor. Every other survivor fails the run.

## Acceptance criteria

- On a clean machine, including one on a network that inspects encrypted traffic, the start command builds the images and brings up `postgres`, `mock-idp` and `api`, and all report healthy.
- The API starts only after the database and identity provider are healthy.
- `GET http://localhost:8000/api/health` returns 200.
- The web interface at `http://localhost:5173` signs an internal user in through the mock provider, receives the session cookie and calls the API through the proxy. The same works for an external user.
- A bearer token from the mock provider is accepted by the API, and a token signed by any other key is rejected.
- Schema migrations run through `migrate` without installing tools on the host.
- Data survives a restart, and `down -v` removes it.

## Not in the local baseline

Caches, message brokers, tracing or metrics stacks, reverse proxies, TLS termination, extra databases and secrets tooling are not added locally without an ADR.
