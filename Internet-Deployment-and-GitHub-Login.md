# Internet Deployment and GitHub Authentication

Njord’s supported public deployment uses the base Compose file plus `compose.github.yaml`, behind an HTTPS nginx reverse proxy that you operate. nginx and Njord share a private Docker network. HTTP between those two containers is intentional; the browser-facing connection must be HTTPS.

```text
browser ── HTTPS ──> nginx ── private Docker HTTP ──> Njord gateway
                                                      ├─ control PostgREST
                                                      ├─ Book PostgREST adapters
                                                      └─ PostgreSQL Unix socket
```

Only nginx is public. The base Compose mapping leaves the gateway available on a configurable host-loopback port for diagnosis. PostgreSQL has IP networking disabled, has no published port, and is not an additional service to expose.

## Prerequisites

You need:

- a Linux server with Docker Engine and Compose v2;
- a DNS name pointing at the server;
- an existing nginx deployment capable of obtaining and renewing a trusted TLS certificate;
- a GitHub account for the initial administrator; and
- the Njord repository’s `docker-compose.yml`, `compose.github.yaml`, `.env.example`, and `deploy/nginx-njord.conf.example`.

This chapter assumes nginx is managed separately, as the project design requires. Njord neither requests certificates nor exposes an HTTP-to-HTTPS redirect service.

## 1. Configure persistent resources

Copy the example and restrict it:

```sh
cp .env.example .env
chmod 0600 .env
```

Set at least these values:

```dotenv
NJORD_IMAGE=ghcr.io/chapeltech/njord@sha256:YOUR_REVIEWED_DIGEST
NJORD_DATA_VOLUME=njord-data
NJORD_INSTALL_EXAMPLES=0
NJORD_ALLOW_UNAUTHENTICATED=0
NJORD_ADMIN_GITHUB_LOGIN=your-lowercase-github-login
NJORD_GITHUB_CLIENT_ID=your-oauth-client-id
NJORD_PUBLIC_URL=https://accounts.example.com
```

Use a reviewed release tag or, preferably, an immutable digest rather than copying the placeholder above. Keep the data-volume name stable for the installation. `NJORD_PUBLIC_URL` is the exact browser-visible HTTPS origin, without a path or trailing slash; it controls OAuth redirects and exact-origin checks on mutations.

## 2. Register the GitHub OAuth application

In GitHub, open **Settings → Developer settings → OAuth Apps → New OAuth App**. GitHub’s [current creation instructions](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/creating-an-oauth-app) describe the screen.

For `accounts.example.com`, enter:

| GitHub field | Value |
|---|---|
| Homepage URL | `https://accounts.example.com` |
| Authorization callback URL | `https://accounts.example.com/auth/callback` |

GitHub OAuth Apps accept one callback URL. Create a separate app for a different public origin rather than trying to make one production client cover arbitrary hosts.

Copy the public client ID to `NJORD_GITHUB_CLIENT_ID`. Store the client secret in the file created in the next step; do not put it in `.env`. GitHub describes the authorization-code exchange in its [OAuth web application flow](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps).

## 3. Create service secrets

The authenticated Compose overlay mounts three read-only files under `/run/secrets`. After running the commands below, put the GitHub OAuth App client secret in `secrets/github_client_secret` with an editor or secret-provisioning tool.

```sh
install -d -m 0700 secrets
install -m 0600 /dev/null secrets/github_client_secret
openssl rand -hex 32 >secrets/session_secret
openssl rand -hex 32 >secrets/postgrest_jwt_secret
chmod 0600 secrets/github_client_secret secrets/session_secret \
  secrets/postgrest_jwt_secret
```

The session and PostgREST JWT secrets above each encode 32 random bytes as 64 hexadecimal characters. Njord requires at least 32 characters, but keeping the full generated values preserves their entropy. Do not print them, pass their values on a command line, commit them, or put them into Compose. `.env.example` lets you change the host source path for each file if your deployment stores secrets elsewhere.

The administrator login is public configuration, not an OAuth credential. At authenticated startup Njord ensures that the login has a prepared identity or invitation, resolving it through GitHub and anchoring it to the immutable numeric user ID only when necessary, then re-enforces global administration. Changing the setting adds the new Admin without revoking the previous one. GitHub likewise recommends treating the durable numeric ID rather than a mutable login as identity in its [OAuth App best practices](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/best-practices-for-creating-an-oauth-app).

## 4. Start Njord and connect nginx

Validate the merged Compose model, pull the pinned image, and start Njord:

```sh
docker compose -f docker-compose.yml -f compose.github.yaml config --quiet
docker compose -f docker-compose.yml -f compose.github.yaml pull njord
docker compose -f docker-compose.yml -f compose.github.yaml \
  up --no-build -d
docker compose -f docker-compose.yml -f compose.github.yaml ps
docker compose -f docker-compose.yml -f compose.github.yaml \
  logs --tail=200 njord
```

Njord creates the named network `njord-edge` by default. On the first deployment, start Njord before a separately managed nginx Compose project tries to join it. In that other project, declare the already-created network as external and attach the nginx service to it:

```yaml
services:
  nginx:
    networks:
      - njord-edge

networks:
  njord-edge:
    external: true
    name: njord-edge
```

Adapt `deploy/nginx-njord.conf.example` inside the HTTPS server for `NJORD_PUBLIC_URL`. Its essential upstream is:

```nginx
location / {
    proxy_pass http://njord:8080;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    client_max_body_size 2m;
}
```

Use the complete supplied example, including its timeouts and security headers, as the starting point. It also defines an access-log format that logs the normalised path rather than the query string; this prevents an OAuth callback code and state from entering access logs. Apply your normal per-client connection and rate limits at nginx. The gateway deliberately does not use forwarded client addresses as authentication input.

If `NJORD_DOCKER_NETWORK` or `NJORD_HTTP_PORT` differs from its default, use the same network name and upstream port in nginx. The host-loopback mapping is not the route between containers.

## 5. Verify the deployment

Check readiness through the public HTTPS origin and the container health state:

```sh
curl --fail --silent --show-error https://accounts.example.com/readyz
docker inspect --format '{{.State.Health.Status}}' \
  "$(docker compose -f docker-compose.yml -f compose.github.yaml ps -q njord)"
docker compose -f docker-compose.yml -f compose.github.yaml exec -T \
  -e PGUSER=postgres njord scripts/migrate-databases --check
```

Open the public URL, choose GitHub login, and authenticate as the exact account configured in `NJORD_ADMIN_GITHUB_LOGIN`. Confirm that **Admin** is visible. A fresh production installation has no example Books; create the first one from **Books**.

Before entering irreplaceable records, make an encrypted backup and complete a restore into a new volume as described in [Backup, Restore, and Maintenance](Protecting-and-Maintaining-Data).

## Invitation-only authentication

The initial administrator is admitted during bootstrap. Thereafter:

- a global administrator can admit a GitHub identity on **Admin** without assigning a Book;
- a Book Admin can invite a GitHub identity directly into that Book as RO, RW, or Admin; and
- an unknown GitHub identity cannot create its own account or obtain a session.

The invitation row is **Pending** until that GitHub account completes its first successful OAuth callback. It then becomes **Active**. See [Book and Access Administration](Books-People-and-Permissions) for the distinction between global administration and per-Book access.

The OAuth round trip uses an unpredictable signed state value with a ten-minute life and PKCE. Njord accepts the configured callback only, verifies the returned immutable GitHub account ID against the invitation, and permits only a normalised same-origin post-login destination. A GitHub login rename changes display data, not the identity binding or permanent PostgreSQL role name.

An established browser session is represented by a random token; PostgreSQL stores only its SHA-256 hash. On HTTPS the session cookie is host-only, `HttpOnly`, `Secure`, and `SameSite=Strict`. Every authenticated RPC POST and logout must carry the exact configured public Origin. The default session lifetime is seven days, and disabling a person revokes their sessions.

## Troubleshooting authentication

**Njord refuses to start.** Authenticated settings are all-or-nothing. Check that client ID, initial administrator login, public URL, and all three readable secret files are present. `compose.github.yaml` forcibly disables unauthenticated mode.

**GitHub reports a callback mismatch.** The OAuth App callback, `NJORD_PUBLIC_URL`, and browser origin must agree exactly: scheme, hostname, and any non-default port. The callback path is always `/auth/callback`.

**nginx cannot resolve `njord`.** Confirm both services are attached to the same named Docker network. If the nginx project declares it external, Njord must create it first.

**Login succeeds at GitHub but Njord denies access.** Confirm the person was invited by exact GitHub login and is not disabled. The authenticated numeric GitHub ID must match the invitation; merely owning a similar or later-renamed login is insufficient.

**Admin is absent.** Admin is intentionally shown only to a global administrator. Book Admin is a separate grant.

**The app redirects to HTTP or another host.** Correct `NJORD_PUBLIC_URL`; forwarded headers do not override Njord’s configured public origin.

Do not solve any of these problems by exposing port 5432, adding a database password, or enabling unauthenticated mode. The full boundary and trusted components are described in [Security Architecture](Security-and-Trust-Boundaries).
