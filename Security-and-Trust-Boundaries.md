# Security Architecture

Njord separates public HTTP, authentication, API transport, authorisation, accounting rules, and privileged database lifecycle work. These components share one container but run as distinct processes with distinct privileges.

The appliance does not protect against a hostile Docker host, stolen backup key, compromised GitHub account, or public unauthenticated mode. For setup, see [Internet Deployment and GitHub Authentication](Internet-Deployment-and-GitHub-Login); for recovery, see [Backup, Restore, and Maintenance](Protecting-and-Maintaining-Data).

## Request paths

A supported public request follows this path:

```text
browser
  | HTTPS
operator-managed nginx
  | plain HTTP on the private Docker network
Njord gateway (static Elm files, OAuth, routing)
  | loopback HTTP
control or selected Book PostgREST
  | peer-authenticated Unix socket
PostgreSQL control database or one physical Book database
```

A second, exceptional path handles physical Book and role lifecycle work:

```text
gateway
  | bounded message on /run/njord/lifecycle.sock
lifecycle broker running as OS user postgres
  | fixed programs and local owner connection
PostgreSQL cluster
```

These divisions answer different questions:

| Component | Responsibility | Not authoritative for |
|---|---|---|
| nginx | Public TLS, edge connection and request policy | User identity, Book access, accounting |
| Gateway | GitHub OAuth, sessions, static files, route selection, short-lived role claims | Ledger calculations and report rules |
| PostgREST | Translate a fixed HTTP RPC into a PostgreSQL call | Business policy or identity choice |
| PostgreSQL | Authorisation, constraints, transactions, accounting rules, reports | Public TLS or OAuth code exchange |
| Elm | Render SQL-described pages and collect edits | Authorisation, tax rules, balances |
| Lifecycle broker | A small set of physical database and role operations | General SQL or arbitrary commands |

The detailed dependency rule is covered in [System Architecture](Architecture-and-SQL-Authority).

## Trust model

The following have installation-wide authority and are fully trusted:

- the host administrator and anyone controlling the Docker daemon or socket;
- the container's root entry point;
- the PostgreSQL operating-system account and database superuser;
- the lifecycle broker;
- anyone holding a backup decryption identity; and
- the separately managed nginx and its TLS configuration for the public channel.

Each can read or alter every Book. A read-only root filesystem cannot constrain the Docker administrator, and database roles cannot constrain the PostgreSQL superuser.

GitHub is trusted for one narrower assertion: the immutable numeric GitHub account id returned by the OAuth API. The mutable login is useful for display and for naming the initially created PostgreSQL role, but it is not the lasting identity key.

Public traffic, browsers, request bodies, imports, report parameters, direct-SQL users, and Book users are untrusted. Database consistency does not prove that accounting evidence or a tax classification is true.

## Network exposure

`docker-compose.yml` publishes the gateway only on the host loopback address:

```text
127.0.0.1:${NJORD_HOST_PORT:-8080}
```

This supports a local demonstration or SSH tunnel. Containers on `njord-edge` can also reach the gateway, so an untrusted member bypasses the host's loopback restriction.

For Internet deployment, nginx alone publishes HTTPS and proxies private HTTP to `http://njord:8080`. Protect the Docker network and attach no unrelated containers.

PostgREST binds to `127.0.0.1` inside the appliance and has no Compose or host port. The gateway is its only intended HTTP caller.

PostgreSQL has no IP listener. Startup uses an empty `listen_addresses`, creates only a private Unix socket, removes the PostgreSQL superuser password, and writes host rules which reject IPv4 and IPv6 connections. Its peer mappings allow:

- the trusted container `root` and OS user `postgres` to become database role `postgres`; and
- OS user `njord` to become only database role `njord_authenticator`.

Other local identities are rejected. Acceptance tests verify that port 5432 is unavailable and the application user cannot become database owner.

Network SQL access is not shipped. Do not expose port 5432, add a password, or weaken `pg_hba.conf` and call that a supported direct-SQL deployment. The design reserves GSSAPI or mutual TLS—not password authentication—for any future network SQL feature.

## Authentication and authorisation

The gateway uses GitHub's OAuth authorization-code flow with unpredictable signed state, PKCE, a callback fixed by `NJORD_PUBLIC_URL`, and a ten-minute state lifetime. It exchanges the code and obtains the numeric id and current login; OAuth access tokens are not stored.

Admission is invitation-only and anchored to the numeric GitHub id resolved at invitation time. A later holder of the same login cannot consume it. The first accepted login atomically consumes the invitation and binds the prepared principal and constrained PostgreSQL role.

The role name derives from the normalised login at invitation. A GitHub rename updates display data but retains the PostgreSQL role and internal principal id. An unknown authenticated user receives no session or Book access.

GitHub does not decide whether someone is a global administrator or may read a Book. Those grants live in Njord. At authenticated startup, Njord ensures that `NJORD_ADMIN_GITHUB_LOGIN` has a prepared identity or invitation, resolving it only when necessary, then re-enforces global administration. Changing the setting adds an Admin without revoking the previous one. Ordinary admissions and Book access are managed as described in [Book and Access Administration](Books-People-and-Permissions).

## Browser sessions and request forgery controls

After OAuth, the browser receives an opaque random bearer token. PostgreSQL stores only its lowercase SHA-256 hash in `njord_control.web_sessions`. Session resolution yields one admitted principal and one database role; a disabled, expired, or revoked session stops resolving immediately. The default absolute lifetime is seven days and the configured value is constrained to between five minutes and thirty days.

On an HTTPS public origin:

- the session cookie is host-only, `Secure`, `HttpOnly`, and `SameSite=Strict`;
- the separately signed OAuth state cookie is host-only, `Secure`, `HttpOnly`, and `SameSite=Lax`, allowing GitHub's top-level callback; and
- both cookies are scoped to `/`.

Logout is a state-changing operation: it first revokes the database session and clears the cookie only after successful revocation. Reusing the old cookie then fails. Disabling a principal revokes all their web sessions as part of the access change.

Authenticated RPCs accept only `POST` with a JSON content type. Every authenticated RPC POST and logout requires the request's `Origin` header to equal the configured public origin exactly. The gateway does not derive this origin from `Host`, `X-Forwarded-Host`, or `X-Forwarded-Proto`, so forged forwarding headers cannot choose the OAuth callback or satisfy the origin check.

The raw browser token never becomes a PostgreSQL role claim. After resolving its hash, the gateway signs a JWT valid for 60 seconds with exactly the server-selected human role and principal id. It replaces, rather than forwards, a caller-supplied Authorization header.

## PostgreSQL authorisation

PostgreSQL applies the following controls in addition to physical Book databases:

1. `njord_authenticator` is the non-owner login used by every PostgREST process. It is `NOINHERIT` and owns no product objects.
2. After validating the gateway's short-lived JWT, PostgREST executes `SET LOCAL ROLE` to one server-selected human role, or to a narrow internal capability.
3. Human roles are not superusers and have no database creation, role creation, replication, row-security bypass, or object ownership powers.
4. Each Book has fixed `NOLOGIN` RO, RW, and Admin capability roles. A human receives exactly the membership recorded by the control catalogue.
5. Database `CONNECT`, schema privileges, table privileges, and function grants enforce the capability. SQL functions and constraints then enforce operation-specific rules.

RO can use stable readers. RW can post and organise accounting data but cannot change Book identity, reporting currency, jurisdiction configuration, archive state, or deletion state. Book Admin can perform those Book-level operations. The installation-wide `global_administrators` grant is separate: administering one Book does not expose the global Admin page.

Access changes update the control catalogue and cluster role membership in the same PostgreSQL transaction. Disabling a principal additionally changes the human role to `NOLOGIN`, removes effective Book capability membership, removes PostgREST's ability to select it, and terminates existing database sessions. Re-enabling restores only memberships still present in the catalogue.

The gateway's own `njord_gateway` role is a `NOLOGIN` capability granted only five control functions: authenticate a verified identity, create a session, resolve a session, revoke a session, and synchronize the Book navigation projection. It is not a human identity and has no general catalogue API.

Book URLs have the form `/api/books/HANDLE/rpc/FUNCTION`. The gateway resolves the handle through the authorised control catalogue, starts the corresponding adapter, and verifies that adapter's actual database identity and schema version. If a JSON body contains `p_book_id`, the gateway injects or checks the URL's handle; it cannot choose another database. PostgreSQL repeats the invariant. Unscoped `/rpc/...` paths and RPC query strings are rejected.

The same roles are intended for future direct SQL. Entering the current socket-only container is trusted administration, not an end-user SQL service.

## Lifecycle broker

`CREATE DATABASE` and `DROP DATABASE` cannot participate in the PostgREST transaction that records a Book lifecycle decision.

The gateway cannot run arbitrary owner SQL. Instead it sends a small JSON message over `/run/njord/lifecycle.sock`. The socket is private to the container and mode `0660`. The broker runs as OS user `postgres`, validates strict Book and role-name patterns, checks the corresponding control-catalogue state, serializes a bounded queue, and invokes only fixed argument-vector programs for:

- Book database creation;
- Book database deletion;
- cleanup of a failed registration; and
- safe human-role provisioning and grants.

A request cannot provide a shell command, executable path, SQL string, or connection endpoint. Inputs are size- and time-bounded, but the broker remains trusted because it creates databases and alters role grants.

Creation, deletion, migration, and physical backup share one exclusive lifecycle lock. The control catalogue records `provisioning`, `ready`, and `deleting` states. Startup reconciliation deterministically completes or removes interrupted work before HTTP is served; only a `ready` Book is routable. Permanent deletion still destroys its physical database and requires a backup for recovery.

## Gateway and browser limits

The gateway accepts only:

- fixed static files;
- documented authentication routes;
- canonical control and Book RPC paths;
- documented methods and JSON content types; and
- syntactically allowlisted Book handles and function names.

It strips hop-by-hop headers and bounds bodies, upstream time, concurrency, session lookups, login attempts, Book starts, resident adapters, and lifecycle work. Defaults include 2 MiB request bodies, 16 MiB upstream bodies, 128 non-probe requests, two concurrent Book starts, and 32 resident adapters. nginx must still apply public per-client limits.

Forwarded client addresses are not identity inputs. nginx must apply per-IP policy and log normalised `$uri`, never `$request` or `$args`, because OAuth callbacks contain code and state values.

Browser responses set a restrictive Content Security Policy, deny framing, disable MIME sniffing, suppress referrers, and disable unnecessary browser capabilities. Scripts are external and same-origin. Inline CSS remains allowed because Elm computes chart geometry and arbitrary account indentation; dynamic data is inserted as text, not interpreted as HTML or CSS.

`/healthz` proves that the gateway can answer. `/readyz` also probes control PostgREST. An unexpected control PostgREST or lifecycle-broker exit drains the gateway and terminates the appliance for Compose restart. A failed Book adapter is discarded and restarted on its next request. This is process recovery rather than high availability: one container and one PostgreSQL cluster remain a single failure domain.

## External valuation acquisition

`njord-price` treats every provider response as untrusted evidence. Provider modules may authenticate, make bounded HTTP requests, parse and cache responses, and emit typed observations. PostgreSQL selects the accounting field, applies units and scaling, performs currency conversion, checks freshness, retains provenance, and updates canonical valuations.

Provider credentials are invocation-time environment variables and must not enter Compose, observations, provenance, logs, or command arguments. Authenticated providers require HTTPS and reject redirects. Request fingerprints contain no credentials. Book sync defaults to the local socket and omits connection details from errors; prefer it or a libpq service/pass file because `--database-uri` can expose a password in shell history or process listings.

Cache keys include a one-way credential-scope hash, preventing authenticated cache sharing between provider accounts. Cached responses are unencrypted; use `/tmp` for ephemeral appliance use or protect and expire persistent storage.

The open property provider sends the postcode and centroid to the Office for National Statistics and derived criteria to HM Land Registry. Observations retain the postcode and transaction identifiers. The model stores no postal-address text; raw query URLs containing postcodes must not enter provenance.

The IBKR insecure-certificate exception applies only to localhost and must never disable TLS verification for a remote endpoint. Provider availability, credentials, quotas, licences, and lawful data use remain operator responsibilities. See [Valuation Sources and Price Synchronisation](Valuation-Sources-and-Price-Synchronisation).

## Container boundary and secrets

The container starts as root because the official PostgreSQL volume may need ownership adoption and the supervisor must start differently privileged processes. Root is therefore explicitly trusted. Once initialised:

- PostgreSQL and the lifecycle broker run as OS user `postgres`;
- the gateway and all PostgREST processes run as OS user `njord`;
- the root filesystem is read-only;
- `/run` and `/tmp` are bounded writable `tmpfs` mounts;
- the PostgreSQL cluster alone occupies the durable volume;
- all Linux capabilities are dropped, then only `CHOWN`, `DAC_OVERRIDE`, `FOWNER`, `KILL`, `SETGID`, and `SETUID` are restored; and
- `no-new-privileges` is enabled.

The application image contains no deployment secrets. Production mounts the GitHub client secret, session secret, and PostgREST JWT secret as read-only mode-`0600` files under `/run/secrets`; the entry point supports the corresponding `_FILE` settings. Keep secrets out of `.env`, source control, image layers, Compose labels, logs, and tickets.

The release build pins base images, verifies the PostgREST checksum, produces an SPDX SBOM, and fails on a known high or critical Trivy finding. Deploy by immutable digest and review every candidate.

## Unauthenticated demonstration mode

`NJORD_ALLOW_UNAUTHENTICATED=1` removes GitHub login and session enforcement. It is restricted to an isolated loopback demonstration. `NJORD_INSTALL_EXAMPLES=1` installs samples during first initialisation.

Loopback does not make this mode safe for valuable data:

- any local process able to reach the port can act as the configured demo database role;
- an SSH port forward extends that access to its client;
- any container attached to `njord-edge` can reach the gateway directly; and
- publishing or proxying the port exposes an accounting system with no user authentication.

Never attach public nginx while demo mode is active. The authenticated `compose.github.yaml` explicitly forces `NJORD_ALLOW_UNAUTHENTICATED=0`, so use both Compose files for an Internet deployment.

## Operator responsibilities

Njord does not supply host hardening, Docker-daemon isolation, public TLS, DNS security, per-client edge throttling, log aggregation, intrusion detection, malware scanning, or a filing authority. Double entry cannot distinguish an authorised false transaction from a true one.

A defensible deployment therefore also requires:

- a maintained host with tightly restricted Docker administration;
- only the intended nginx on the private network;
- HTTPS and a correctly configured GitHub OAuth App;
- immutable image selection and reviewed upgrades;
- secret rotation and minimal administrative membership;
- tested encrypted, off-host backups; and
- monitoring and an incident procedure.

Compose and OAuth acceptance suites test the network, process, identity, session, role, lifecycle, migration, and restore boundaries. Tests make the controls reproducible; they do not replace secure operation or accounting review.
