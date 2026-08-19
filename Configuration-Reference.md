# Configuration Reference

Njord's supported appliance configuration is the environment consumed by `docker-compose.yml` plus three secret files in the GitHub-authenticated overlay. Copy `.env.example` to `.env`; Compose reads it without exporting the variables into your shell.

## Image and Compose identity

| Variable | Default | Meaning |
|---|---|---|
| `NJORD_IMAGE` | `ghcr.io/chapeltech/njord:latest` | Appliance image. Pin a release tag or digest for real data. |
| `NJORD_COMPOSE_PROJECT` | `njord` | Compose project name. Changing it changes Compose resource identity. |
| `NJORD_DATA_VOLUME` | `njord-data` | Named volume containing the entire PostgreSQL cluster. Treat the name as durable configuration. |
| `NJORD_DOCKER_NETWORK` | `njord-edge` | Named network created by Njord and shared with a separately managed reverse proxy. |

The public image contains Linux AMD64 and ARM64 variants; Docker selects the matching one on ordinary x86-64 servers, Apple Silicon Macs, and ARM64 Linux hosts.

Do not casually rename the data volume. A new name gives the container an empty cluster and can look like data loss even though the old volume still exists.

## HTTP binding

| Variable | Default | Meaning |
|---|---|---|
| `NJORD_HOST_PORT` | `8080` | Host port published on `127.0.0.1` only. |
| `NJORD_HTTP_PORT` | `8080` | Unprivileged port used by the gateway inside the container. Must be from 1024 through 65535. |
| `NJORD_PUBLIC_URL` | Empty | Exact external HTTPS origin in authenticated mode, such as `https://accounts.example.com`. |

The base Compose file always binds the host port to loopback. An external nginx container reaches `http://njord:8080` over the shared Docker network, not through the host's loopback mapping. If `NJORD_HTTP_PORT` changes, change the nginx upstream port as well.

`NJORD_PUBLIC_URL` has no trailing path. Its origin is used for OAuth redirects and same-origin request checks, so the scheme and host must match the browser-visible address.

## Demonstration mode

| Variable | Default | Allowed values | Meaning |
|---|---|---|---|
| `NJORD_INSTALL_EXAMPLES` | `0` in `.env.example` | `0`, `1` | Install the populated demo Books while creating a new cluster. |
| `NJORD_ALLOW_UNAUTHENTICATED` | `0` | `0`, `1` | Permit the isolated local demonstration without GitHub login. |

Example installation is a first-initialisation choice. Setting it later does not overwrite or repopulate an existing cluster.

For a loopback-only demo:

```sh
NJORD_INSTALL_EXAMPLES=1 NJORD_ALLOW_UNAUTHENTICATED=1 \
  docker compose up --no-build -d
```

Never combine unauthenticated mode with an Internet-facing proxy. `compose.github.yaml` explicitly forces it back to `0`.

## GitHub OAuth

| Variable | Required | Meaning |
|---|---|---|
| `NJORD_ADMIN_GITHUB_LOGIN` | Yes | GitHub login whose prepared identity or invitation is ensured at startup and whose global Admin grant is re-enforced every startup; also the basis of its stable PostgreSQL role name. |
| `NJORD_GITHUB_CLIENT_ID` | Yes | Public client ID of the GitHub OAuth App. |
| `NJORD_PUBLIC_URL` | Yes | Browser-visible HTTPS origin. |

The OAuth App callback URL is exactly:

```text
https://YOUR-HOST/auth/callback
```

All authentication settings are all-or-nothing. The appliance refuses to start with a partial GitHub configuration or with neither complete authentication nor explicit local-demo permission.

At authenticated startup, Njord ensures that the configured login has a prepared identity or invitation, resolving it through GitHub only when necessary, then re-enforces its global Admin grant. Changing `NJORD_ADMIN_GITHUB_LOGIN` adds the newly configured principal; it neither renames nor revokes the previous Admin. Manage ordinary admissions in Admin and Book access in each Book.

## Secret files

`compose.github.yaml` mounts three read-only files. Their host paths may be changed with these variables:

| Path variable | Default host path | Contents |
|---|---|---|
| `NJORD_GITHUB_CLIENT_SECRET_FILE` | `./secrets/github_client_secret` | OAuth App client secret |
| `NJORD_SESSION_SECRET_FILE` | `./secrets/session_secret` | At least 32 random bytes used to sign and verify the temporary GitHub OAuth login state |
| `NJORD_POSTGREST_JWT_SECRET_FILE` | `./secrets/postgrest_jwt_secret` | At least 32 random bytes used for the gateway-to-PostgREST role claim |

Create the directory and secrets without printing them:

```sh
install -d -m 0700 secrets
openssl rand -hex 32 >secrets/session_secret
openssl rand -hex 32 >secrets/postgrest_jwt_secret
touch secrets/github_client_secret
chmod 0600 secrets/session_secret secrets/postgrest_jwt_secret \
  secrets/github_client_secret
```

Put the GitHub-provided client secret in the remaining file using an editor or secret-provisioning tool. Do not commit `.env` or `secrets/`, put secret values on a command line, or store them in the Compose file.

## Valuation-provider environment

Valuation credentials are supplied only to an explicit `njord-price` invocation. They are not appliance startup settings and must not be stored in `.env` or Compose.

| Variable | Provider or purpose |
|---|---|
| `TWELVE_DATA_API_KEY` | Twelve Data API key |
| `MARKETDATA_TOKEN` | MarketData.app bearer token |
| `IBKR_ACCESS_TOKEN` | Hosted IBKR Web API bearer token |
| `IBKR_BASE_URL` | IBKR Web API or local Client Portal Gateway endpoint |
| `IBKR_ALLOW_INSECURE_LOCALHOST_TLS` | Accept the local IBKR gateway certificate; localhost only |
| `NJORD_PRICE_CACHE_DIR` | HTTP cache root; use `/tmp` for ephemeral appliance use |

The ECB, UK HPI, and open UK property providers require no credential. Provider endpoint overrides exist for development and tests but are not ordinary appliance configuration. See [Valuation Sources and Price Synchronisation](Valuation-Sources-and-Price-Synchronisation).

## Start commands

Local demonstration:

```sh
docker compose pull njord
NJORD_ALLOW_UNAUTHENTICATED=1 docker compose up --no-build -d
```

Authenticated deployment:

```sh
docker compose -f docker-compose.yml -f compose.github.yaml pull njord
docker compose -f docker-compose.yml -f compose.github.yaml \
  up --no-build -d
```

Njord creates its named network. Start it before a separately managed nginx Compose project tries to join that network.

## Fixed boundaries

The appliance exposes no PostgreSQL host, port, password, or connection string. PostgreSQL has IP listening disabled and accepts only peer-mapped local Unix-socket identities inside the container. A Book sync therefore defaults to `dbname=HANDLE` over the local socket. Do not add a `5432` port mapping.

Process-pool sizes, request limits, lifecycle timeouts, and internal PostgREST addresses have guarded implementation defaults. They are useful to developers and tests but are not part of the ordinary appliance configuration surface. Change them only while reading the corresponding gateway source and operating under a tested capacity plan.

For a guided installation, see [Local Installation and Operation](Running-Njord) and [Internet Deployment and GitHub Authentication](Internet-Deployment-and-GitHub-Login). For recovery-sensitive changes, see [Backup, Restore, and Maintenance](Protecting-and-Maintaining-Data).
