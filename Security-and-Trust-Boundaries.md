# Security and Trust Boundaries

Njord's security model separates public HTTP, authentication, API transport, authorisation, accounting rules, and privileged database lifecycle work. The pieces ship in one container for deployment convenience, but they remain different processes with different privileges.

This chapter describes the controls actually shipped. It is not a claim that the appliance can defend a hostile Docker host, a stolen backup key, a compromised GitHub account, or careless publication of unauthenticated demo mode. For setup, see [Internet Deployment and GitHub Login](Internet-Deployment-and-GitHub-Login); for recovery, see [Protecting and Maintaining Data](Protecting-and-Maintaining-Data).

## The request path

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

The detailed dependency rule is covered in [Architecture and SQL Authority](Architecture-and-SQL-Authority).

## Who and what is trusted

Some powers cannot be confined by application permissions. Njord therefore treats the following as fully trusted:

- the host administrator and Docker daemon;
- anyone permitted to use the Docker socket or join the Docker administration group;
- the container's root entry point;
- the PostgreSQL operating-system account and database superuser;
- the lifecycle broker;
- anyone holding a backup decryption identity; and
- the separately managed nginx and its TLS configuration for the public channel.

Anyone controlling one of those can read or alter every Book. A read-only root filesystem does not constrain the host's Docker administrator, and database roles do not protect data from the PostgreSQL superuser.

GitHub is trusted for one narrower assertion: the immutable numeric GitHub account id returned by the OAuth API. The mutable login is useful for display and for naming the initially created PostgreSQL role, but it is not the lasting identity key.

Public traffic, browsers, request bodies, imported financial records, report parameters, direct-SQL users, and Book users are untrusted. They are expected to exercise only their explicit permissions. Accounting evidence may also be inaccurate without being malicious; database consistency is not proof that a receipt or tax classification is true.

## Network boundary

`docker-compose.yml` publishes the gateway only on the host loopback address:

```text
127.0.0.1:${NJORD_HOST_PORT:-8080}
```

This is convenient for a local demo or an SSH tunnel. It is not the public deployment boundary. The gateway is also reachable by containers attached to the named Docker network, normally `njord-edge`. An untrusted container on that network can bypass the host's loopback restriction.

For an Internet deployment, nginx alone publishes a public HTTPS port. It joins the private Docker network and proxies plain HTTP to `http://njord:8080`. TLS terminates at nginx; Njord does not claim confidentiality for traffic on a hostile Docker network. Protect that network and do not attach unrelated containers.

PostgREST is more tightly confined: its normal and administrative servers bind to `127.0.0.1` **inside** the appliance. They are not Compose services or host ports. The gateway is the only intended HTTP caller.

PostgreSQL has no IP listener. Startup uses an empty `listen_addresses`, creates only a private Unix socket, removes the PostgreSQL superuser password, and writes host rules which reject IPv4 and IPv6 connections. Its peer mappings allow:

- the trusted container `root` and OS user `postgres` to become database role `postgres`; and
- OS user `njord` to become only database role `njord_authenticator`.

Other local identities are rejected. The Compose acceptance test verifies that TCP port 5432 is unavailable and the unprivileged application user cannot authenticate as the database owner.

Network SQL access is not shipped. Do not expose port 5432, add a password, or weaken `pg_hba.conf` and call that a supported direct-SQL deployment. The design reserves GSSAPI or mutual TLS—not password authentication—for any future network SQL feature.

## GitHub authenticates; Njord authorizes

The gateway uses GitHub's OAuth authorization-code flow. It generates unpredictable state and a PKCE verifier, signs a state cookie, fixes the callback from `NJORD_PUBLIC_URL`, and rejects state after ten minutes. It exchanges the returned code itself and asks GitHub for the user's numeric id and current login. OAuth access tokens are not stored in a Book or the control database.

Admission is invitation-only. An operational invitation is anchored to the numeric GitHub id resolved at invitation time. A person who happens to acquire the same login later cannot consume that invitation. Creating the invitation prepares the stable Njord principal and its constrained PostgreSQL human role. On first accepted login, control SQL atomically consumes the invitation and binds that principal to the verified GitHub identity.

The role name is the normalised lowercase GitHub login at invitation creation. If the GitHub account is renamed, Njord updates the observed provider login but keeps the original PostgreSQL role and stable internal principal id. This preserves grants and audit identity. An unknown but correctly authenticated GitHub user receives no session or Book access.

GitHub does not decide whether someone is a global administrator or may read a Book. Those grants live in Njord. The configured `NJORD_ADMIN_GITHUB_LOGIN` bootstraps the first global administrator; subsequent access is managed as described in [Books, People, and Permissions](Books-People-and-Permissions).

## Browser sessions and request forgery

After OAuth, the browser receives an opaque random bearer token. PostgreSQL stores only its lowercase SHA-256 hash in `njord_control.web_sessions`. Session resolution yields one admitted principal and one database role; a disabled, expired, or revoked session stops resolving immediately. The default absolute lifetime is seven days and the configured value is constrained to between five minutes and thirty days.

On an HTTPS public origin:

- the session cookie is host-only, `Secure`, `HttpOnly`, and `SameSite=Strict`;
- the separately signed OAuth state cookie is host-only, `Secure`, `HttpOnly`, and `SameSite=Lax`, allowing GitHub's top-level callback; and
- both cookies are scoped to `/`.

Logout is a state-changing operation: it first revokes the database session and clears the cookie only after successful revocation. Reusing the old cookie then fails. Disabling a principal revokes all their web sessions as part of the access change.

Authenticated RPCs accept only `POST` with a JSON content type. Mutations and logout require the request's `Origin` header to equal the configured public origin exactly. The gateway does not derive this origin from `Host`, `X-Forwarded-Host`, or `X-Forwarded-Proto`, so forged forwarding headers cannot choose the OAuth callback or satisfy the origin check.

The raw browser token never becomes a PostgreSQL role claim. After resolving its hash, the gateway signs a JWT valid for 60 seconds with exactly the server-selected human role and principal id. It replaces, rather than forwards, a caller-supplied Authorization header.

## PostgreSQL authorisation

An installation has one cluster, one control database, and one physical database per Book. The control database contains principals, global administrators, the Book catalogue, memberships, invitations, and sessions; it contains no ledger postings. Each Book database contains exactly one Book's ledger and report-pack state.

That physical split is useful but not sufficient by itself. PostgreSQL also applies several layers:

1. `njord_authenticator` is the non-owner login used by every PostgREST process. It is `NOINHERIT` and owns no product objects.
2. After validating the gateway's short-lived JWT, PostgREST executes `SET LOCAL ROLE` to one server-selected human role, or to a narrow internal capability.
3. Human roles are not superusers and have no database creation, role creation, replication, row-security bypass, or object ownership powers.
4. Each Book has fixed `NOLOGIN` RO, RW, and Admin capability roles. A human receives exactly the membership recorded by the control catalogue.
5. Database `CONNECT`, schema privileges, table privileges, and function grants enforce the capability. SQL functions and constraints then enforce operation-specific rules.

RO can use stable readers. RW can post and organise accounting data but cannot change Book identity, reporting currency, jurisdiction configuration, archive state, or deletion state. Book Admin can perform those Book-level operations. The installation-wide `global_administrators` grant is separate: administering one Book does not expose the global Admin page.

Access changes update the control catalogue and cluster role membership in the same PostgreSQL transaction. Disabling a principal additionally changes the human role to `NOLOGIN`, removes effective Book capability membership, removes PostgREST's ability to select it, and terminates existing database sessions. Re-enabling restores only memberships still present in the catalogue.

The gateway's own `njord_gateway` role is a `NOLOGIN` capability granted only five control functions: authenticate a verified identity, create a session, resolve a session, revoke a session, and synchronize the Book navigation projection. It is not a human identity and has no general catalogue API.

Book URLs have the form `/api/books/HANDLE/rpc/FUNCTION`. The gateway resolves the handle through the authorised control catalogue, starts the corresponding adapter, and verifies that adapter's actual database identity and schema version. If a JSON body contains `p_book_id`, the gateway injects or checks the URL's handle; it cannot choose another database. PostgreSQL repeats the invariant. Unscoped `/rpc/...` paths and RPC query strings are rejected.

The same human roles are intended to govern future direct SQL as govern the Web UI. The current appliance, however, exposes no network SQL endpoint. Entering the container as a trusted operator is administrative access, not an end-user direct-SQL service.

## Why the lifecycle broker exists

Most Njord work ends in a normal PostgreSQL transaction. `CREATE DATABASE` and `DROP DATABASE` cannot participate in the PostgREST transaction which records a Book lifecycle decision. They are the operational exception.

The gateway cannot run arbitrary owner SQL. Instead it sends a small JSON message over `/run/njord/lifecycle.sock`. The socket is private to the container and mode `0660`. The broker runs as OS user `postgres`, validates strict Book and role-name patterns, checks the corresponding control-catalogue state, serializes a bounded queue, and invokes only fixed argument-vector programs for:

- Book database creation;
- Book database deletion;
- cleanup of a failed registration; and
- safe human-role provisioning and grants.

A request cannot provide a shell command, executable path, SQL string, or database connection endpoint. Inputs are size- and time-bounded. This substantially narrows the privilege transition, but the broker remains trusted: it can create and delete databases and alter role grants.

Creation, deletion, migration, and physical backup share one exclusive lifecycle lock. The control catalogue records `provisioning`, `ready`, and `deleting` states. Startup reconciliation deterministically completes or removes interrupted work before HTTP is served; only a `ready` Book is routable. Permanent deletion still destroys its physical database and requires a backup for recovery.

## Gateway and browser controls

The gateway accepts a deliberately small surface:

- fixed static files;
- documented authentication routes;
- canonical control and Book RPC paths;
- documented methods and JSON content types; and
- syntactically allowlisted Book handles and function names.

It strips hop-by-hop headers and bounds request bodies, upstream responses, upstream time, total concurrent requests, concurrent requests per session, session lookups, login attempts, concurrent Book starts, resident Book adapters, and lifecycle work. The defaults include a 2 MiB request-body limit, a 16 MiB upstream-body limit, 128 concurrent non-probe requests, two simultaneous Book starts, and 32 resident Book adapters. These are availability controls, not a substitute for nginx's public per-client limits.

The gateway deliberately ignores forwarded client addresses for identity and redirects. Consequently nginx must apply the public per-IP connection and request policy. Its access log should record normalised `$uri`, never `$request` or `$args`, because an OAuth callback query contains a code and state value.

Browser responses set a restrictive Content Security Policy, deny framing, disable MIME sniffing, suppress referrers, and disable unnecessary browser capabilities. Scripts are external and same-origin. Inline CSS remains allowed because Elm computes chart geometry and arbitrary account indentation; dynamic data is inserted as text, not interpreted as HTML or CSS.

`/healthz` proves only that the gateway can answer. `/readyz` additionally probes control PostgREST. An unexpected control PostgREST or lifecycle-broker exit drains the gateway and terminates the appliance for Compose restart. A failed Book adapter is discarded and starts again on a later request. This is process recovery, not high availability: the appliance remains one container and one durable PostgreSQL cluster.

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

The release build pins base images and verifies the downloaded PostgREST archive checksum. `scripts/build-release` labels a versioned image, creates an SPDX JSON software bill of materials, and fails when Trivy finds a known high or critical image vulnerability. A clean scan is evidence about known packages at that time, not proof that the application or host has no vulnerability. Deploy by immutable digest and repeat the review for each candidate.

## Unauthenticated demo mode

Setting `NJORD_ALLOW_UNAUTHENTICATED=1` deliberately removes GitHub login and browser-session enforcement. It is intended only for an isolated demonstration, normally with the base Compose port bound to `127.0.0.1`. `NJORD_INSTALL_EXAMPLES=1` installs sample Books when initialising a new volume.

Loopback does not make this mode safe for valuable data:

- any local process able to reach the port can act as the configured demo database role;
- an SSH port forward extends that access to its client;
- any container attached to `njord-edge` can reach the gateway directly; and
- publishing or proxying the port exposes an accounting system with no user authentication.

Never attach public nginx while demo mode is active. The authenticated `compose.github.yaml` explicitly forces `NJORD_ALLOW_UNAUTHENTICATED=0`, so use both Compose files for an Internet deployment.

## What remains the operator's responsibility

Njord does not supply host hardening, Docker-daemon isolation, public TLS, DNS security, per-client edge throttling, log aggregation, intrusion detection, malware scanning, or a filing authority. It cannot distinguish an authorised but false transaction from a true one merely because both satisfy double entry.

A defensible deployment therefore also requires:

- a maintained host with tightly restricted Docker administration;
- only the intended nginx on the private network;
- HTTPS and a correctly configured GitHub OAuth App;
- immutable image selection and reviewed upgrades;
- secret rotation and minimal administrative membership;
- tested encrypted, off-host backups; and
- monitoring and an incident procedure.

The Compose and OAuth acceptance suites exercise the central claims: loopback publication, no PostgreSQL TCP listener or owner password, non-root public processes, constrained peer authentication, OAuth state and PKCE, production cookie attributes, exact-origin checks, invitation admission, GitHub rename handling, logout revocation, RO/RW/Admin boundaries, principal disablement, crash recovery, migration refusal, and clean-volume restore. Tests make those boundaries reproducible; they do not remove the need to operate the host and review the books.
