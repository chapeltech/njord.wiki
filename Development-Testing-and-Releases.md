# Development, Testing, and Release Process

Njord is a database product with HTTP, Elm, and Haskell components. Tests follow the same boundaries: constraints and calculations in SQL, transport through PostgREST, interaction in a browser, provider acquisition in Haskell, and packaging in Compose.

## Source layout and build

The source tree is organised by boundary:

| Path | Contents |
| --- | --- |
| `sql/` | Every production SQL module, loader, grant script, and migration |
| `examples/` | Demonstration Books and compatibility fixtures; never production reference data |
| `frontend/` | Elm source, bootstrap code, static HTML, and CSS |
| `price/` | Haskell provider adapters, synchronisation, command-line interface, and tests |
| `scripts/` | Database lifecycle, migration, runtime, backup, restore, and release programs |
| `tests/` | SQL, HTTP, browser, topology, process, OAuth, and Compose tests |
| `.github/workflows/` | Multi-platform container publication |

`npm ci` installs the pinned Elm compiler and Playwright. `npm run build` compiles `frontend/src/Main.elm` to `frontend/app.js`; `frontend/bootstrap.js` and the compiled asset are served directly. Node runs the gateway and lifecycle broker.

The checked Haskell dependency set is in `cabal.project.freeze`. `cabal test all` builds and tests the provider library, CLI, exact observation formats, property models, and Book synchronisation. `cabal run exe:njord-price -- providers` runs the development executable.

For a local multi-database development installation, `scripts/init-development-databases` creates a control database and the selected example Book databases. It refuses to overwrite existing databases unless the explicit demo-rebuild switch is set. `npm run dev` rebuilds Elm and starts the control adapter, gateway, broker, and on-demand Book adapters; PostgREST must already be installed, for example with `scripts/install-postgrest`.

The Docker build is the supported appliance build. Builder stages compile Elm and the `njord-price` Haskell executable. The build downloads PostgREST 14.16 with architecture-specific checksums, then assembles PostgreSQL 18, PostgREST, the gateway, broker, price client, SQL, and static assets. The runtime image supports Linux AMD64 and ARM64.

## SQL load order and fixtures

`sql/control.sql` and `sql/njord.sql` are ordered production loaders. A new Book loads `njord.sql`, calls `api.create_book()`, then loads `book-database.sql` to seal its singleton identity and install direct-SQL surfaces.

Production SQL belongs under `sql/`; invented balances and market prices belong under `examples/`. The normal examples each create one Book in one physical database. `examples/njord-demo.sql` is an intentional all-in-one compatibility fixture used by the broad regression/API suite and is not the production topology.

## Test layers

The documented release gate runs these commands from a clean checkout:

```sh
cabal test all
npm ci
npm audit
npm run build
tests/run.sh
tests/book-migration.sh
tests/topology.sh
tests/api.sh
npm run test:compose
npm run test:compose-oauth
git diff --check
```

They cover different failure classes:

| Test | Principal responsibility |
| --- | --- |
| `cabal test all` | Provider adapters, observation contracts, property models, batch behaviour, and synchronisation mapping |
| `tests/run.sh` and `tests/basic.sql` | Loads the SQL fixture twice, then exercises ledger, hierarchy, valuation, report, pack, and mutation invariants directly in PostgreSQL |
| `tests/book-migration.sh` | Book migrations from version 2 through version 4, including valuation-source and synchronisation contracts |
| `tests/topology.sh` and `tests/control-auth.sql` | Physical Book isolation, control membership, safe role shape, grants, owner preservation, and concurrent authorisation changes |
| `tests/api.sh` | Compiles Elm, runs a disposable PostgREST and gateway, checks RPC shapes and exact values, then runs the Playwright browser suite |
| `tests/browser.mjs` | Navigation, multiple tabs, language switching, generic reports, register editing, split transactions, reconciliation, and forms |
| `tests/compose.sh` | Appliance hardening, socket-only PostgreSQL, health, lifecycle crash recovery, migrations, persistence, backup and restore, grants, and exact state recovery |
| `tests/compose-oauth.sh` | Public-path OAuth through nginx, invitation admission, RO/RW/Admin boundaries, rename anchoring, disable/enable, expiry, logout, and direct-SQL parity |

Targeted Node tests—`test:gateway`, `test:supervisor`, `test:broker`, and `test:oauth`—support work on their respective components but do not replace the full suites.

Put accounting assertions in SQL. Use API tests for component contracts, error transport, roles, and lossless values; use browser tests for focus, keyboard behaviour, navigation, accessibility, and generic rendering.

Tests create disposable databases and cluster roles. Their cleanup logic is part of their safety; do not point their database-name variables at a valuable installation.

## Schema migrations

The control database and every Book database have separate append-only `schema_migrations` ledgers. Each entry records a positive contiguous version, immutable name, SHA-256 checksum, and application time. `scripts/schema-versions` declares control version 2 and Book version 4.

Control version 2 adds SQL-owned Help navigation. Book version 3 adds external valuation sources and observations; Book version 4 adds provider configuration and the explicit synchronisation contract.

`scripts/migrate-database` verifies that migration filenames are contiguous and end at the product's expected version. It rejects a partial ledger, a modified name or checksum, a newer database, and implicit adoption of an unversioned database. Each new migration and its ledger insert commit together under an advisory lock. `scripts/migrate-databases` checks the control database, reconciles lifecycle state, checks every ready Book, and reapplies Book access grants after migration.

Version 1 is the first supported production baseline. The installer may explicitly adopt its own freshly loaded fingerprint; ordinary startup may not use that escape hatch. Releases append migrations and advance the version constants rather than edit an already applied migration.

Startup completes migration and Book-lifecycle reconciliation before PostgREST serves requests. An incompatible version is a startup failure, not a degraded read-only mode. A clean encrypted cluster backup and restore is the rollback boundary for a committed forward migration.

## Release gate

The authoritative checklist is in `OPERATIONS.md`. Beyond the test commands, it requires a clean, reviewed revision; review of `SECURITY.md`; and an exact candidate image.

`scripts/build-release` requires an explicit version, labels the image with the Git revision, records its image id, produces an SPDX JSON SBOM with Syft, and runs Trivy. A known High or Critical image vulnerability makes that build fail. The release operator retains the SBOM, image id, immutable registry digest, test and scan results, workflow run, and approval record. The candidate must also be rehearsed on a clean staging volume through login, Book mutation, report generation, encrypted backup, and clean-volume restore.

This scanning step is operator-run because Syft and Trivy mount the Docker socket. It is not part of the public appliance process.

## GitHub publication

`.github/workflows/publish-container.yaml` publishes `ghcr.io/chapeltech/njord` on pushes to `master`, on `v*` tags, and by manual dispatch. Separate native AMD64 and ARM64 GitHub runners build images by digest; a final job assembles the multi-platform manifest. A `master` push receives `latest` and a full source-SHA tag. A semantic version tag receives the tag, full version, major/minor version, and source-SHA metadata. GitHub Actions also emits BuildKit provenance and an SBOM.

The publication workflow builds and pushes; it does not run the complete release gate shown above. Passing a registry build is therefore not evidence that the SQL, browser, OAuth, restore, audit, and vulnerability checks were completed. A version tag should point only at the exact revision that already passed that gate.

For real data, deploy an immutable version tag or digest rather than following `latest`. The supported public topology is Compose plus the GitHub-auth overlay behind operator-managed HTTPS nginx. The base Compose port is loopback-only, and unauthenticated mode is solely for an isolated demonstration.

## Release scope

The release machinery covers fresh version-1 installation, control migration from version 1 to 2, Book migration from version 2 through 4, same-version restart, controlled adoption of installer output, refusal of future or checksum-divergent schemas, native multi-architecture publication, and clean-cluster restore.

Future work such as official filing artefacts, network PostgreSQL access, generic pack-settings forms, or new chart grammars must add appropriate models and test layers. Network SQL, if introduced, is intended to use GSSAPI or mutual TLS rather than passwords. None of those plans should be documented as shipped behaviour until its SQL contract, security review, operational path, and tests exist.
