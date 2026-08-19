# Local Installation and Operation

Njord is distributed as one container containing PostgreSQL, PostgREST, the HTTP gateway, compiled Elm interface, and Haskell `njord-price` client. One Docker volume holds the durable PostgreSQL cluster. The public image, `ghcr.io/chapeltech/njord`, has native Linux AMD64 and ARM64 variants; Docker selects the correct image on x86-64, ARM64 Linux, and Apple Silicon Macs.

This chapter starts a local, populated demonstration. It is unauthenticated and must remain private to the machine. For real data or Internet access, use [Internet Deployment and GitHub Authentication](Internet-Deployment-and-GitHub-Login).

## Prerequisites

Install Docker Engine with Docker Compose v2. On macOS, Docker Desktop includes the engine, command-line client, and Compose. On Linux, Docker documents both Desktop and the Compose plugin in its [current installation guide](https://docs.docker.com/compose/install/).

Obtain the repository files and work from its root, where `docker-compose.yml` and `.env.example` live. Confirm Compose v2 is available:

```sh
docker compose version
```

The package is public, so an ordinary pull does not require a GitHub container-registry login. GitHub documents anonymous pulls for public container packages in its [Container registry guide](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry).

## Starting a populated demonstration

Create your local configuration, pull the published image, and start it:

```sh
cp .env.example .env
docker compose pull njord
NJORD_INSTALL_EXAMPLES=1 NJORD_ALLOW_UNAUTHENTICATED=1 \
  docker compose up --no-build -d
```

Then open:

```text
http://127.0.0.1:8080
```

`NJORD_INSTALL_EXAMPLES=1` installs demonstration Books only during first initialisation. `NJORD_ALLOW_UNAUTHENTICATED=1` gives every request the same identity, with no isolation between visitors.

Compose publishes only on `127.0.0.1`, but another container on the same Docker network can still reach the service. Never attach unauthenticated mode to a public reverse proxy or use it for confidential data.

The demonstration Books contain invented people, identifiers, values, and deadlines and are intended only for exploration.

## Compose resources

The base Compose file creates three durable or named objects:

| Object | Default | Purpose |
|---|---|---|
| Container/service | `njord` | Runs the complete appliance. |
| Volume | `njord-data` | Holds the whole PostgreSQL cluster: control data, every Book, roles, and migration ledgers. |
| Network | `njord-edge` | Allows a separately managed reverse proxy to reach the gateway in an authenticated deployment. |

The volume is the data. Keep its name stable. If `NJORD_DATA_VOLUME` is changed after initialisation, Njord sees a different volume and initialises a new cluster; the old data may still exist under the old volume name, but it is no longer mounted.

PostgreSQL does not listen on an IP address, and Compose publishes no database port. It accepts only peer-mapped Unix-socket connections inside the appliance. PostgREST listeners are likewise internal. The only host mapping is the gateway’s loopback HTTP port.

## Common commands

Show the running state and recent logs:

```sh
docker compose ps
docker compose logs --tail=200 njord
```

Follow new log messages until interrupted:

```sh
docker compose logs --follow njord
```

Check the gateway and its control-database dependency:

```sh
curl --fail http://127.0.0.1:8080/healthz
curl --fail http://127.0.0.1:8080/readyz
```

`/healthz` is liveness. `/readyz` also requires the control PostgREST service and is the container’s built-in health check. A failed Book adapter is discarded and started again on a later request; adapters otherwise remain resident, up to the configured capacity.

Stop and restart without removing data:

```sh
docker compose stop njord
docker compose start njord
```

Remove the container and network while preserving the named volume:

```sh
docker compose down
```

Start it again in demo mode with:

```sh
NJORD_INSTALL_EXAMPLES=1 NJORD_ALLOW_UNAUTHENTICATED=1 \
  docker compose up --no-build -d
```

Alternatively, put those two demonstration values in `.env` on a machine which will never expose this instance. `docker compose down --volumes` destroys the cluster; use it only after verifying a recoverable backup.

## Valuation acquisition

List the installed market and property providers:

```sh
docker compose exec njord njord-price providers
```

After a Book Admin configures valuation sources on the Book page, preview every due observation through the local PostgreSQL socket:

```sh
docker compose exec --user postgres njord \
  njord-price sync --book BOOK_HANDLE --dry-run
```

Provider credentials are invocation-time environment variables. Remove `--dry-run` to record the complete batch. A failure records none of it; no fallback or background schedule is used. See [Valuation Sources and Price Synchronisation](Valuation-Sources-and-Price-Synchronisation).

## Port and image selection

Edit `.env` to change the host’s loopback port:

```dotenv
NJORD_HOST_PORT=8090
```

The browser address is then `http://127.0.0.1:8090`. `NJORD_HTTP_PORT` is the port inside the container and normally remains `8080`; if an authenticated deployment changes it, the reverse proxy upstream must change too.

The default image is:

```dotenv
NJORD_IMAGE=ghcr.io/chapeltech/njord:latest
```

`latest` is convenient for evaluation. Before entering real data, select a reviewed release tag or immutable digest. A digest identifies the exact image even if a tag later moves.

## Startup validation

On a new volume the entrypoint initializes PostgreSQL and loads the schemas. Later starts validate and apply ordered migrations before serving HTTP. A missing or changed migration, newer database, or failed migration stops startup.

The container begins as root to adopt the volume and supervise initialisation. PostgreSQL and the lifecycle broker then run as `postgres`; the gateway and PostgREST run as `njord`. The image filesystem is read-only, with bounded temporary filesystems for `/run` and `/tmp`.

The private lifecycle broker performs fixed Book creation and deletion operations over a Unix socket; it accepts neither client SQL nor shell commands. A Book appears only after provisioning reaches `ready`, and startup reconciles interrupted lifecycle states.

## Startup failures

If the container exits immediately, inspect its logs:

```sh
docker compose logs --tail=200 njord
```

Typical causes are:

- **Authentication is incomplete.** Without the explicit local-demo switch, all GitHub OAuth values and secret files are required together. Partial OAuth configuration is rejected.
- **Port 8080 is already in use.** Choose another `NJORD_HOST_PORT` in `.env`.
- **The image cannot be pulled.** Confirm Internet access and the image name. The published package is public; a private fork needs registry credentials.
- **A migration check failed.** Do not run fresh loaders over the existing volume or edit its migration ledger. Preserve logs and follow the restore or upgrade procedure in [Backup, Restore, and Maintenance](Protecting-and-Maintaining-Data).
- **The expected examples are absent.** Examples install only on first initialisation. An already initialised volume is left untouched.

For all variables, see [Configuration Reference](Configuration-Reference). For authenticated deployment, continue with [Internet Deployment and GitHub Authentication](Internet-Deployment-and-GitHub-Login).
