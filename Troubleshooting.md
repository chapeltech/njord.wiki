# Troubleshooting

Begin with the rendered configuration and container state rather than guessing from a browser symptom:

```sh
docker compose config --quiet
docker compose ps
docker compose logs --tail=200 njord
curl --fail --silent --show-error http://127.0.0.1:8080/healthz
curl --fail --silent --show-error http://127.0.0.1:8080/readyz
```

For an authenticated installation, add `-f docker-compose.yml -f compose.github.yaml` to every Compose command and test the public HTTPS URL as well.

## The image pull says `unauthorized`

First confirm the image name is `ghcr.io/chapeltech/njord:latest` or a published release tag. Public GHCR packages permit anonymous pulls. If the package or chosen version is private, authenticate Docker with a classic token carrying `read:packages`:

```sh
printf '%s' "$CR_PAT" | \
  docker login ghcr.io -u YOUR-GITHUB-LOGIN --password-stdin
docker compose pull njord
```

Do not put the token in `.env`, the Compose file, or shell history.

If Compose then tries to build locally and complains that `Dockerfile` is absent, the Compose file is stale. The deployment file no longer contains a `build:` fallback; download the matching `docker-compose.yml` from the repository or use a complete source checkout for a deliberate local build.

## `network njord-edge declared as external, but could not be found`

This also indicates an older Compose file. Current `docker-compose.yml` creates the named network itself. Update the file and start Njord first; a separately managed nginx Compose project then joins that network as external.

If you intentionally changed `NJORD_DOCKER_NETWORK`, use the identical name in nginx. Check the actual network with:

```sh
docker compose config | sed -n '/networks:/,$p'
docker network ls
```

## The appliance refuses to start without GitHub authentication

That is the fail-closed default. For an isolated loopback demonstration, opt in explicitly:

```sh
NJORD_ALLOW_UNAUTHENTICATED=1 docker compose up --no-build -d
```

The base file publishes only `127.0.0.1`, but do not attach an unauthenticated instance to an Internet-facing proxy. For a real deployment, complete all GitHub settings and use `compose.github.yaml` instead.

## Port 8080 is already occupied

Choose another loopback host port without changing the container port:

```dotenv
NJORD_HOST_PORT=8081
```

Then open `http://127.0.0.1:8081`. Inspect the effective mapping with `docker compose port njord 8080`.

## The container starts and immediately exits

Read its first error, not only the final exit code:

```sh
docker compose logs --no-log-prefix --tail=300 njord
```

Common deliberate refusals include:

- only some of the GitHub authentication settings were supplied;
- a session or PostgREST JWT secret has fewer than 32 bytes;
- a secret file is missing, unreadable, or mounted at the wrong path;
- `NJORD_ADMIN_GITHUB_LOGIN` and the database role identity conflict;
- a port or numeric limit is outside its accepted range;
- an existing database has a newer, missing, or checksum-mismatched migration; or
- PostgreSQL found an incompatible old data-directory layout.

Do not delete the volume to make a migration error disappear. Preserve it, retain the currently running image when possible, and follow the recovery procedure in [Protecting and Maintaining Data](Protecting-and-Maintaining-Data).

## GitHub says the callback URL is wrong

The OAuth App callback and Njord's public origin must describe the same site:

```text
NJORD_PUBLIC_URL=https://accounts.example.com
Callback URL=https://accounts.example.com/auth/callback
```

The browser must actually use that HTTPS origin. nginx must preserve the ordinary proxy headers shown in the supplied example. Do not configure the internal `http://njord:8080` address as the GitHub callback.

After changing OAuth configuration, recreate the container so it receives the new environment:

```sh
docker compose -f docker-compose.yml -f compose.github.yaml \
  up --no-build -d --force-recreate
```

## A GitHub user remains pending

“Pending” means there is an invitation but no completed identity binding. Preparing the invitation has already created the principal and constrained PostgreSQL role. The invited person must sign in through GitHub; on the successful OAuth callback, Njord verifies the immutable GitHub numeric ID, consumes the invitation, and binds that identity to the prepared principal.

Check that the invitation names the current GitHub login and has not expired or been revoked. Do not admit an unexpected user merely to make the status change. An uninvited GitHub account receives no session or role.

Global admission and Book membership are separate. A successfully admitted user can still see no Book until a Book Admin grants RO, RW, or Admin access.

## Admin is absent

Admin is an installation-wide grant. Book-level Admin does not imply it. Only principals recorded as global administrators receive the global Admin tab and API.

On the first authenticated initialisation, the login in `NJORD_ADMIN_GITHUB_LOGIN` is invited and granted global Admin. Changing that variable later is not an administration-transfer mechanism. The browser Admin page can manage admissions but cannot promote another global administrator; transferring or adding that grant currently requires trusted-operator intervention outside the Web UI.

## A Book or country report is absent

Check scope in this order:

1. Is the Book open, rather than the unscoped Books or Admin page?
2. Does the Book have the intended explicit entity type and reporting currency?
3. Was the country profile actually saved, with a period and standard root hierarchy?
4. Does the optional Panama property or Taiwan manufacturing extension exist where required?
5. Does the user have access to this Book?

Currency makes a pack available; it never activates the pack. Open the Book page and read its configuration checks. Once a report opens, read its own validation messages as well.

## A report is empty or does not agree with another report

First compare its as-of date or inclusive period, reporting currency at that date, and mapping prerequisites. Then inspect the Trial Balance and the report's warnings.

Common legitimate causes include:

- Profit & Loss is a period flow while the Balance Sheet is an accumulated position;
- Net Worth uses current estimates while the Balance Sheet uses posted book values;
- an invoice schedule includes only properly linked invoices, while the control account may also contain unlinked postings;
- a tax working paper excludes unmapped activity rather than guessing; and
- a missing dated exchange rate prevents reliable conversion.

The generic Cash Flow and valuation reports also have documented current limitations; see [Current Limitations and Future Work](Current-Limitations-and-Future-Work).

## The browser shows old navigation or styling

Confirm the running image digest and recreate the container after pulling:

```sh
docker compose pull njord
docker compose up --no-build -d --force-recreate
docker compose images
```

Then perform a normal hard reload. If the HTTP health checks succeed but an interaction still fails, preserve the browser console error, failing request and response, selected Book/report/account, and exact keystrokes. A database validation error is useful evidence; include its code and message without including OAuth cookies or secrets.

## Health and readiness differ

`/healthz` answers whether the HTTP process is alive. `/readyz` additionally checks the control PostgREST adapter and control SQL path. It does not start or probe a Book adapter: that path is exercised only by a request for the particular Book. A healthy but unready appliance therefore points to the control-side PostgreSQL, migration, or PostgREST path; a Book-specific failure must be reproduced with a Book request and diagnosed in the labelled logs. Inspect container health and logs:

```sh
docker inspect --format '{{json .State.Health}}' \
  "$(docker compose ps -q njord)"
docker compose logs --since=10m njord
```

Avoid restart loops while diagnosing durable-state failures: repeated startup does not repair an invalid migration ledger.

## The data appears to have vanished

Stop before creating Books or importing anything. Check whether `NJORD_DATA_VOLUME`, the Compose project, or the working directory changed:

```sh
docker compose config | sed -n '/volumes:/,$p'
docker volume ls
docker inspect njord-data
```

Compose may have attached a new empty volume while the old named volume remains intact. Point `.env` back to the correct explicit name and restart. Never use `docker compose down -v` on data you intend to keep.

If the original volume is damaged or was deleted, restore an encrypted whole-cluster backup into a new empty volume. Do not restore over the only remaining copy.
