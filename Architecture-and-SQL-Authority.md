# Architecture and SQL Authority

Njord treats PostgreSQL as the application, not merely as its persistence layer. The schema owns accounting rules, authorisation, mutations, page models, report definitions, labels, and validation. PostgREST translates HTTP requests into calls on that SQL surface. Elm renders the result and supplies interaction mechanics; it does not decide whether a transaction balances, which reports a Book may use, or what a field means.

The dependency direction is deliberately one-way:

```text
Elm presentation
    -> same-origin gateway
        -> control or Book PostgREST adapter
            -> PostgreSQL api schema
                -> private views and base tables
```

This matters beyond aesthetics. A direct `psql` user, an import, the web application, and a future client all encounter the same constraints and calculations. A client-side check may improve feedback, but it cannot be the only thing preventing invalid accounting data.

## One cluster, several databases

An installation has one PostgreSQL cluster, one control database, and one physical database for each Book.

| Database | Authoritative contents |
| --- | --- |
| Control | Principals, GitHub invitations and identity bindings, web sessions, global administrators, the Book catalogue, Book membership, provisioning state, and initial Book-creation choices |
| A Book database | Exactly one Book's settings, accounts, transactions, postings, reconciliation state, valuations, report-pack configuration, and reports |

There are no Book-named tables or per-Book schemas. Every Book database has the same ordinary names, including `accounts`, `transactions`, `postings`, `accts`, `xactions`, `xaction_bits`, `njord`, and `api`. The Book handle is also its PostgreSQL database name. A trigger requires the sole `books.id` to equal `current_database()`, and deletion of that singleton row is forbidden. Selecting a database therefore selects a ledger.

The control catalogue repeats a few Book identity fields for navigation. Those fields are a projection, not a second accounting record. The Book database remains authoritative for its display name, entity type, reporting-currency history, and archive state; the gateway refreshes the control projection from the Book's `book_identity` component after reads and mutations.

This topology creates a useful hard boundary. A query against one Book cannot accidentally scan another Book's postings, and a Book can be addressed or removed as a physical ledger. The shipped backup and restore procedures nevertheless operate on the whole PostgreSQL cluster, not on one Book in isolation. The retained `book_id` columns are still valuable as referential-integrity fields and in portable exports, but they are guards rather than tenant selectors.

## The HTTP path

PostgREST connects to one database at a time. Njord therefore runs one control adapter and starts a Book adapter on demand for each active Book. Book adapters use small pools and remain resident until application shutdown or Book deletion.

The gateway exposes only scoped routes:

```text
/api/control/rpc/FUNCTION
/api/books/HANDLE/rpc/FUNCTION
```

It rejects unscoped `/rpc/FUNCTION` requests. It resolves `HANDLE` through the authorised control catalogue, injects or checks the Book id in the request body, and sends the request to an adapter connected to that physical database. Before forwarding the first request, it calls `api.adapter_status()` as the authenticated Book role and verifies both `current_database()` and the durable Book schema version.

PostgREST exposes only the `api` schema. Book adapters add `public` and `njord` to the SQL search path, while the control adapter adds `public` and `njord_control`; those base tables and helper views do not become HTTP resources. Public page and mutation functions appear as `/rpc` endpoints. Each request runs in a PostgreSQL transaction; an exception rolls the entire request back and becomes the API error.

A normal page load combines two independently canonical models: the control database's `api.shell_page()` and one Book database page function. The composition is routing work, not business logic. The Book function returns an ordered stream of `api.page_component` values, each with a component type, order, stable key, and JSON payload. SQL supplies complete tables, choices, editability, validation, and computed values. Elm decodes known component shapes and renders them.

## Authentication and authorisation

Each admitted person has one cluster-wide PostgreSQL login role. GitHub's immutable numeric user id anchors the external identity; the original normalised GitHub login supplies the role name. A later GitHub rename updates observed identity data but does not rename the database role or the internal principal UUID.

Each Book also has three deterministic `NOLOGIN`, `NOINHERIT` capability roles. Control membership maps onto them as follows:

| Control membership | Book capability | Meaning |
| --- | --- | --- |
| `viewer` | RO | Read Book data and stable report/page functions |
| `editor` | RW | RO plus accounting mutations and a deliberately enumerated set of writable tables and account columns |
| `owner` | Admin | Full Book-table mutation and Book identity, pack, currency, archive, and deletion administration |

Changing `njord_control.book_memberships` changes the human role's capability membership in the same PostgreSQL transaction. Web requests use a short-lived signed role claim so PostgREST performs `SET LOCAL ROLE`; direct SQL uses the same human role and reaches the same grants. Global administration is a separate grant and is never implied by owning a Book.

Njord currently does not use row-level security policies to separate Books or users. Separation comes from physical databases, database `CONNECT`, capability-role membership, schema/table/column/routine grants, and capability checks inside SQL functions. Human and capability roles are nevertheless created with `NOBYPASSRLS`, so adding a carefully designed policy later would not be silently defeated. The present design must not be described as RLS-based tenancy.

## Loading a database

The ordered loaders make dependencies visible. `sql/control.sql` resets and loads:

```text
presentation.sql
control-schema.sql
control-roles.sql
auth.sql
control-gateway.sql
control-pages.sql
control-lifecycle.sql
```

`sql/njord.sql` resets and loads a Book product in this order:

```text
drop.sql
schema.sql
currencies.sql
reference-data.sql
updating.sql
reports.sql
api-foundation.sql
uk-business.sql
panama.sql
taiwan.sql
jurisdictions.sql
api.sql
```

`examples/new-book.sql` invokes that loader, creates the one Book through SQL, and then loads `book-database.sql` to seal its physical identity and install clean direct-SQL views and overloads. The control and Book loaders are production definitions. Demonstration facts live under `examples/`, not under `sql/`.

Pack order is intentional. Core tables and report helpers exist before a pack loads; all packs exist before `jurisdictions.sql` installs cross-pack exclusivity; and all catalogue and row contracts exist before `api.sql` composes them.

## Necessary non-SQL work

SQL authority is not a claim that PostgreSQL should terminate OAuth or supervise operating-system processes. The current JavaScript gateway serves the compiled Elm files, performs GitHub OAuth, signs short-lived PostgREST claims, routes requests, and supervises adapters. A narrow lifecycle broker creates and drops physical databases because PostgreSQL cannot run `CREATE DATABASE` or `DROP DATABASE` inside the transaction surrounding a PostgREST RPC.

Those components may transport verified identity and invoke fixed operations. They may not calculate accounting values, choose accounts, synthesize report rows, or reinterpret validation. Book creation and deletion use explicit `provisioning`, `ready`, and `deleting` states so their unavoidable cross-database steps can be reconciled after a crash.

The supported appliance packages PostgreSQL, PostgREST, the gateway, broker, and compiled Elm into one image, while retaining these process boundaries. PostgreSQL is the only durable component and listens only on its private Unix socket. External TLS termination is an operator concern.

## What “SQL is authoritative” requires

A feature is complete only when its durable model, invariants, mutation path, canonical read/page surface, and SQL tests exist. REST tests should prove faithful transport, and browser tests should prove interaction and display. Neither layer may compensate for a missing database rule.

External extraction tools such as OCR are allowed future components, but their output must enter as untrusted candidate data. PostgreSQL must still decide whether and how that candidate becomes an accounting record.
