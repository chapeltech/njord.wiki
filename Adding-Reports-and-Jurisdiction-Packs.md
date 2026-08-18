# Adding Reports and Jurisdiction Packs

There are two materially different extensions. Adding a report to an existing report family is usually confined to SQL report metadata and a normalised row branch. Adding a jurisdiction pack introduces new domain facts, constraints, configuration, eligibility, and reports, so it must integrate with several explicit composition points.

In both cases, begin with the accounting question and its authoritative facts. Do not begin with an Elm table. If the proposed calculation cannot be stated and tested against SQL rows, its interface is premature.

## Add a tabular report to an existing family

The current families are `ordinary`, `uk_company`, `panama_business`, `panama_residential_property`, `taiwan_business`, and `taiwan_manufacturing`. To add a report within one of them:

1. Choose a stable, language-neutral `report_id`.
2. Add a row to that family's catalogue view, including order, title, description, `as_of` or `period`, group, and profile kind.
3. Add ordered column rows with stable column ids, SQL-owned labels, alignment, value format, and at most the intended tree column.
4. Add the accounting query and normalize it in the family's row function: `core_report_rows`, `uk_company_report_rows`, `panama_report_rows`, or `taiwan_report_rows`.
5. Emit stable `row_key` values. Where the report is hierarchical, emit `row_kind`, account identity, preorder, and depth rather than embedding spaces in a label.
6. Add validation that fails conspicuously for missing setup, unsupported cases, incomplete mappings, or unavailable valuations.
7. Add SQL and PostgREST assertions for catalogue visibility, default dates, columns, exact cells, ordering, totals, and failure cases. Add browser coverage when the interaction differs, not to retest the arithmetic.

Use `njord.report_payload()` and the text/number cell helpers instead of constructing a subtly different JSON shape. Keep exact values in PostgreSQL numeric form and include the lossless display representation expected by the generic decoder.

Use the shared dated helpers. Pack reports should obtain their default period through `report_periods` and `njord.report_default_period()`. Currency-aware calculations should use `njord.reporting_rate()` or the existing report-posting surfaces, not the Book's current currency or a copied “latest rate” query. Otherwise a later currency change can rewrite history.

Do not make the report available by inspecting a Book name, account name, or currency alone. Add it to the correct explicit profile. Personal Books always receive the ordinary reports; pack reports appear only when SQL says the configured profile is ready.

## Add a bar chart

The existing Elm renderer accepts one series of normalised bars. Add chart metadata with `report_id`, `chart_order`, stable `chart_id`, title, value label, and format, then emit ordered points with the same chart id, label, exact value, and suffix.

At present `report_bar_charts` is composed generically, while the point-producing branch in `api.report_page()` explicitly emits Net Worth history. A new chart therefore needs a SQL extension to that point compositor, or a prior refactor to a generic point source. It should not need new Elm if it remains a single-series bar chart. Multiple series or a different visual form would require a new generic display contract.

## Shape of a jurisdiction pack

The current packs keep one jurisdiction's domain in one production SQL file: `uk-business.sql`, `panama.sql`, or `taiwan.sql`. A pack should own:

- compact reference tables and data;
- profiles and explicit periods;
- purpose-specific account mappings and control accounts;
- evidence or operational tables that cannot be derived from ledger postings;
- validators, triggers, and deferred cross-row constraints;
- readiness functions and validation messages;
- report catalogue, column, and normalised-row contracts;
- Book-page status and configuration components; and
- one atomic configuration mutation for the supported setup envelope.

Keep the base ledger jurisdiction-neutral. `schema.sql` should not acquire a local tax category because one pack needs it. Conversely, do not hide a genuine jurisdiction rule in generic API code.

The ledger remains authoritative for money. An invoice register may add invoice number and tax treatment; a manufacturing movement may link stock quantity and production context; a statutory mapping may classify an expense. None should duplicate a mutable monetary total that is already a posting. Where metadata depends on a posting, foreign keys and triggers should protect its account, sign, amount, and date.

Configuration should be explicit and atomic. A profile, its first period, and required control accounts must not be left half-created by a sequence of browser calls. The current `api.configure_uk_company`, `api.configure_panama_business`, and `api.configure_taiwan_business` functions lock the Book, validate eligibility and reference values, ensure the required standard hierarchy, write related rows, and return the canonical Book page in one transaction.

Base jurisdiction profiles are mutually exclusive. `jurisdictions.sql` composes them in `njord.book_jurisdiction_profiles`, checks compatible entity type and reporting asset, and enforces at most one jurisdiction. Extensions such as Panama residential property and Taiwan manufacturing are children of their base profile, not competing jurisdictions.

## Current integration points for a new pack

A wholly new pack is not yet plug-in discovery. It requires deliberate edits to the following SQL composition points:

- insert its file in `sql/njord.sql` after `api-foundation.sql` and before `jurisdictions.sql` and `api.sql`;
- extend `jurisdictions.sql` with its eligible reporting assets, profile projection, and serialized/deferred triggers;
- union its catalogue and columns into `report_catalog` and `report_columns` in `api.sql`, and compose any chart definitions into `report_bar_charts`;
- add any normalised periods to `report_periods`;
- add explicit branches to `njord.report_rows()`, `njord.report_profile_available()`, and `njord.report_pack_validation_messages()`;
- compose its Book components in `api.book_page()`;
- add intended editor-writable tables to `njord.rw_table_catalog` in `book-database.sql`; and
- make its API functions subject to the expected RO/RW/Admin grant profile, including Admin-only `configure_*` routines.

That explicit list is useful: a jurisdiction cannot become accidentally active merely because a table exists. It also means “add a pack in one SQL file” describes ownership, not automatic registration.

The current Book settings screen decodes UK, Panama, and Taiwan component types explicitly in Elm. A new pack with a new settings layout therefore needs presentation wiring in Elm today, although all eligibility, options, validation, and mutation policy remain SQL-owned. Generalizing settings into a SQL-defined form schema is possible future work; it has not been implemented.

## Labels and languages

Use stable ids for stored facts and joins. User-visible common vocabulary belongs in `presentation.sql`, with `en-GB`, `es-PA`, and `zh-TW` values on the same semantic-key row. The completeness check must continue to pass before a locale is enabled.

Current report catalogues are not locale-indexed: core, UK, and Panama reports are English, while Taiwan report text is Traditional Chinese. A new pack should choose its supported report language honestly and keep every title, group, column, validation message, and textual cell in SQL. Do not add an Elm translation table. If multilingual report catalogues are introduced, extend the SQL contract and fallback checks first.

## Safety and review checklist

Before considering a pack complete, verify:

- every table has the necessary primary, unique, foreign-key, finite-value, and date-range constraints;
- cross-row rules are serialized where concurrent writes could evade a check;
- deferred constraints validate final transaction state where related rows may be changed in either order;
- unmapped or unsupported cases fail closed or appear as explicit review rows;
- reporting periods cannot overlap where the domain forbids it;
- eligibility is based on explicit profile data, never inference;
- RO, RW, and Admin behave correctly through direct SQL and PostgREST;
- the report library exposes exactly the intended profiles and extensions;
- example data remains under `examples/`; and
- the documentation calls working papers working papers.

Njord's current UK, Panama, and Taiwan outputs prepare and explain figures. They are not electronic filings, legal opinions, or promises that a return is complete. A future filing layer would need immutable approved periods, official schemas and validation, reproducible artefacts, submission evidence, and versioned rules. It must consume the same SQL facts; it must not turn a visually plausible report into an alleged filing.

## Schema evolution

Fresh-database loaders and upgrade migrations serve different purposes. Update the loader so a new Book receives the complete current product. For a released installation, append the corresponding control or Book migration, advance the matching value in `scripts/schema-versions`, and leave every applied migration's filename and checksum unchanged. `scripts/migrate-database` applies one file and its ledger row in a single transaction; the cluster-wide `scripts/migrate-databases` path then recomputes Book grants.

The present production baseline is version 1 and has no supported predecessor. That does not make future destructive loader rebuilds an upgrade strategy. Once a schema has held real data, the migration and restore contracts are the product.
