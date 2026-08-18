# Protecting and Maintaining Data

Njord keeps the control catalogue, every Book, PostgreSQL roles, and browser-session records in one PostgreSQL cluster. In the appliance that cluster occupies one Docker volume. The volume is durable across container replacement, but it is not a backup: deleting it, losing its host, or corrupting its storage can still destroy the installation.

The supported recovery unit is therefore the **whole cluster**. A Book is a separate database, but its access grants and identity catalogue also depend on cluster-wide state. Restoring an arbitrary table dump, one database, or only the visible ledger can leave a Book inconsistent with its roles and control record.

This chapter gives the operating discipline for real data. Read [Running Njord](Running-Njord) and [Internet Deployment and GitHub Login](Internet-Deployment-and-GitHub-Login) first, and use [Security and Trust Boundaries](Security-and-Trust-Boundaries) when deciding who may perform these operations.

## Decide what recovery means

Before entering irreplaceable data, write down four facts:

- the maximum acceptable loss of recent work—the recovery-point objective;
- the maximum acceptable outage—the recovery-time objective;
- how many backup generations will be retained, and where; and
- the people permitted to operate the server and decrypt a backup.

Those decisions determine the schedule. A nightly backup cannot meet a one-hour recovery-point objective, and an archive which has never been restored provides no credible recovery-time estimate.

The cluster backup does not copy external objects merely named by the database. In particular, an evidence URI is a reference, not an embedded receipt. Preserve referenced documents under a separate, tested policy and keep their identifiers stable; see [Expenses, Evidence, and Long-Lived Assets](Expenses-Evidence-and-Long-Lived-Assets).

For a real deployment:

- pin `NJORD_IMAGE` to the reviewed version tag or, preferably, immutable registry digest;
- keep `NJORD_INSTALL_EXAMPLES=0` and `NJORD_ALLOW_UNAUTHENTICATED=0`;
- choose a durable `NJORD_DATA_VOLUME` and do not casually rename it;
- retain the exact image reference and PostgreSQL major version with each backup record; and
- keep at least one encrypted generation off the Docker host.

## What the backup contains

`scripts/backup-cluster-encrypted` runs a checked physical PostgreSQL backup and streams it directly through `age`. The physical backup includes:

- the `njord` control database;
- every physical Book database;
- cluster roles and Book capability memberships;
- session and GitHub identity metadata;
- the WAL needed for a consistent base backup; and
- a PostgreSQL backup manifest with SHA-256 checksums.

The script first runs `scripts/migrate-databases --check`; it refuses to bless an incompatible or incomplete schema as a recovery point. It also takes the same exclusive lifecycle lock used by schema migration and Book creation or deletion. Normal ledger writes may continue while `pg_basebackup` makes its consistent snapshot, but lifecycle operations wait.

The implementation temporarily stages roughly one uncompressed cluster copy under the durable PostgreSQL parent directory before producing the compressed stream. Check free space before starting. The encrypted wrapper writes no persistent plaintext archive, provided its standard output is redirected only to the intended encrypted file. The lower-level `scripts/backup-cluster` emits plaintext and is suitable only as a trusted pipe; do not retain its output in production.

## Create an encrypted backup

Generate an `age` identity on a separate operator workstation. Keep the private identity there; copy only its public recipient text to the server as `secrets/backup_age_recipient`. The recipient is public material, but restricting the file still reduces accidental substitution.

On the server:

```sh
install -d -m 0700 backups
chmod 0600 secrets/backup_age_recipient

backup="backups/njord-$(date -u +%Y%m%dT%H%M%SZ).tar.gz.age"
docker compose -f docker-compose.yml -f compose.github.yaml exec -T \
  -e PGUSER=postgres njord scripts/backup-cluster-encrypted \
  "$(cat secrets/backup_age_recipient)" >"$backup"
test -s "$backup"
```

`-T` matters: it prevents terminal handling from corrupting the binary stream. A nonempty file proves only that bytes were written. Copy it off-host, then verify the complete encrypted stream on the workstation which holds the private identity:

```sh
age --decrypt --identity njord-backup-age-identity \
  NJORD_BACKUP.tar.gz.age | gzip -t
```

A successful `gzip -t` detects truncation or corruption of the compressed stream. It does not prove that the database can serve Njord. Only the clean-volume rehearsal below tests decryption, PostgreSQL's backup manifest, schema compatibility, roles, Book access, and useful accounting results together.

For each generation record the UTC creation time, source image digest, volume and host, verification result, off-host destination, retention expiry, and eventual restore result. Protect several generations: a perfectly copied backup made after unnoticed corruption is still corrupt history.

## Restore into a clean volume

Never restore over the live volume. Preserve it until the replacement has passed acceptance, even when it is suspected of damage. Use the exact image which produced the backup when possible and always a compatible PostgreSQL major version. The current restore program accepts PostgreSQL 18 archives.

First stop the service without deleting its volume, then create a new named volume:

```sh
docker compose -f docker-compose.yml -f compose.github.yaml stop njord
docker volume create njord-restored-data
```

Temporarily place the required private `age` identity on the restore host with mode `0600`. Select the producing image explicitly and run its restore entry point:

```sh
restore_image='ghcr.io/chapeltech/njord:REPLACE_WITH_PRODUCING_TAG'

docker run --rm --user root \
  --volume njord-restored-data:/var/lib/postgresql \
  --volume "$PWD/backups:/backup:ro" \
  --volume "$PWD/secrets/backup_age_identity:/run/secrets/backup_age_identity:ro" \
  --entrypoint /opt/njord/scripts/restore-cluster-encrypted \
  "$restore_image" /run/secrets/backup_age_identity \
  /backup/NJORD_BACKUP.tar.gz.age
```

The restore path decrypts to private temporary storage, rejects unsafe archive paths and special archive members, requires a PostgreSQL 18 data directory, runs `pg_verifybackup`, and refuses a nonempty target. It then installs the verified cluster with PostgreSQL ownership. A failure does not make a partly restored volume safe to reuse; discard that new test volume and begin again with another empty one.

Set `NJORD_DATA_VOLUME=njord-restored-data` in `.env`, start the authenticated deployment, and check its migration ledgers:

```sh
docker compose -f docker-compose.yml -f compose.github.yaml up --no-build -d
docker compose -f docker-compose.yml -f compose.github.yaml exec -T \
  -e PGUSER=postgres njord scripts/migrate-databases --check
```

Then verify more than startup:

1. Sign in and confirm enabled and disabled users, the global administrators, the Book list, and each important Book ACL.
2. Compare transaction, posting, and unreconciled-posting counts with the backup record.
3. Compare selected account balances and a representative generic and country-pack report.
4. Make and reverse a harmless test mutation if the rehearsal permits it.
5. Remove the temporary private identity from the restore host.

Keep the old volume untouched until the restored service has passed this acceptance and produced a newly verified backup. Never use `docker compose down --volumes` as part of routine maintenance.

## Upgrade without pretending rollback is automatic

Njord stores an append-only migration ledger in the control database and another in every Book database. A migration records a contiguous version, name, checksum, and application time. At startup the appliance:

- rejects a missing, partial, or non-contiguous ledger;
- checks the name and checksum of every already-applied migration;
- refuses a database newer than the application;
- applies missing migrations in order and transactionally; and
- recomputes Book grants after Book migrations.

Version 1 is the first supported production baseline, not a promise that arbitrary older development databases can be adopted. Do not edit a migration ledger, modify an applied migration file, or run fresh-install loaders over durable data.

For an upgrade:

1. Record the current image digest, volume, schema versions, health, and a small data snapshot.
2. Pass the release checks for the candidate and create a verified encrypted pre-upgrade backup.
3. Pull the candidate by immutable reference, stop Njord gracefully, change `NJORD_IMAGE`, and start with `--no-build`.
4. Watch the logs and `/readyz`, run `scripts/migrate-databases --check`, sign in, perform one representative mutation, and inspect representative reports.
5. Retain the old image, old volume, and backup until acceptance and a restore rehearsal succeed.

If no migration committed and the old image accepts the current schema, selecting the old image may suffice. Otherwise, changing an image tag is **not** a database rollback. Stop the candidate, restore the pre-upgrade archive into a clean volume, select the old image and restored volume, and repeat acceptance.

## Monitor the whole service

Njord exposes two probes:

| Probe | Meaning | Important limitation |
|---|---|---|
| `/healthz` | The HTTP gateway is alive. | It does not prove PostgreSQL or PostgREST is usable. |
| `/readyz` | The gateway can reach the control PostgREST dependency. | It does not exercise every Book adapter or report. |

The image's Docker health check uses `/readyz`; Compose restarts the appliance after a fatal supervised-process failure. Poll readiness through the public nginx route as well as inspecting container health:

```sh
curl --fail --silent --show-error https://accounts.example.com/readyz
docker compose -f docker-compose.yml -f compose.github.yaml ps
docker compose -f docker-compose.yml -f compose.github.yaml logs --tail=200 njord
```

Alert on `unhealthy`, restarts, exits, nginx 5xx or 429 responses, unusual latency, migration failures, authentication failures, lifecycle errors, PostgreSQL errors, and incomplete graceful shutdown. Exercise at least one important Book periodically: a Book adapter starts on demand and a failed one is retried on a later request, so control readiness alone cannot attest to every Book.

Monitor free bytes and inodes under Docker's data root. To inspect database size and connection pressure through the local administrative socket:

```sh
docker compose -f docker-compose.yml -f compose.github.yaml exec -T \
  -e PGUSER=postgres njord psql -X -d postgres -c \
  "SELECT datname, pg_size_pretty(pg_database_size(datname)) AS size
     FROM pg_database WHERE datallowconn
     ORDER BY pg_database_size(datname) DESC"

docker compose -f docker-compose.yml -f compose.github.yaml exec -T \
  -e PGUSER=postgres njord psql -X -d postgres -c \
  "SELECT datname, count(*) AS connections
     FROM pg_stat_activity GROUP BY datname ORDER BY connections DESC"
```

Also alert when the latest off-host encrypted backup or clean restore is older than its objective. Review admitted principals, global administrators, disabled state, Book ACLs, and unexpected role attributes.

The shipped `docker-compose.yml` does **not** configure a logging driver or retention limits. Configure Docker's logging policy or an external collector deliberately, test it, and ensure it cannot record secrets or OAuth query strings. Disk exhaustion by unbounded logs is otherwise an operator risk.

## Respond to a suspected compromise

Preservation comes before tidying.

1. Remove the nginx route or otherwise stop new public traffic. If hostile writes may continue, stop Njord gracefully. Do not delete the container, volume, logs, or backups.
2. Record UTC time, symptoms, image and container identifiers, rendered Compose configuration, host state, and affected identities.
3. Preserve logs and container metadata before retention removes them:

   ```sh
   install -d -m 0700 incident
   docker compose -f docker-compose.yml -f compose.github.yaml logs \
     --no-color --timestamps njord >incident/njord.log
   docker inspect "$(docker compose -f docker-compose.yml -f compose.github.yaml \
     ps -q njord)" >incident/njord-container.json
   ```

4. If useful, take an encrypted evidential backup without overwriting known-good history. Treat it as suspect evidence, not automatically as the recovery source.
5. Disable affected ordinary identities in **Admin**. Njord revokes their web sessions, changes their PostgreSQL human role to `NOLOGIN`, removes effective Book capability memberships, and terminates existing database sessions. Preserve another enabled global administrator before altering a global administrator's grant.
6. If every browser session may be exposed, revoke all of them in the control database:

   ```sh
   docker compose -f docker-compose.yml -f compose.github.yaml exec -T \
     -e PGUSER=postgres njord psql -X -d njord -v ON_ERROR_STOP=1 -c \
     "UPDATE njord_control.web_sessions
         SET revoked_at = clock_timestamp()
       WHERE revoked_at IS NULL"
   ```

7. Rotate affected GitHub, session, PostgREST JWT, nginx TLS, and backup credentials as applicable. Inspect Book access and accounting changes during the incident window.
8. If ledger integrity cannot be established, restore a known-good pre-incident generation into a clean volume. Preserve the suspect volume read-only and re-enter only independently verified later transactions.
9. Restore public routing only after full deployment acceptance. Record the compromised interval, recovered-data boundary, decisions, rotations, and corrective changes.

## Rotate secrets deliberately

Njord's three application secrets are files, not `.env` values. Write replacements through a mode-`0600` temporary file followed by an atomic rename, then recreate the service with both Compose files.

- Replacing the **GitHub client secret** affects new OAuth exchanges. Test a new login before revoking the old GitHub value. Existing Njord sessions remain valid unless separately revoked.
- Replacing the **session secret** invalidates signed OAuth state already in flight. It does not revoke established database-backed browser sessions.
- Replacing the **PostgREST JWT secret** requires the gateway and every adapter to restart with the same value. Existing internal claims expire after 60 seconds; browser sessions need not be discarded unless they were also exposed.
- For an **age identity**, generate the replacement off-host and install only its recipient on the server. Keep each old private identity until every retained archive encrypted to it has expired or been re-encrypted. Prove the replacement with a clean restore.
- Rotate **TLS keys** in the separately managed nginx deployment. Njord deliberately receives plain HTTP on the private Docker network.

Never put secret values in `.env`, command-line arguments, image layers, Compose labels, logs, tickets, or release records. Protect the Docker socket and Docker-group membership as administrative access: either can reach the durable volume and trusted container processes.

The aim is not merely to possess encrypted files. It is to know, by repeated rehearsal, exactly which state they preserve and how long a trustworthy recovery takes.
