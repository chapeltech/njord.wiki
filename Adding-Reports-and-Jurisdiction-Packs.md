# Extending Reports and Jurisdiction Packs

Adding a report to an existing family usually requires SQL metadata and a normalised row branch. A jurisdiction pack also introduces domain facts, constraints, configuration, eligibility, and reports, so it has additional composition points.

Begin with the accounting question and its authoritative facts. State and test the calculation in SQL before designing its presentation.

## Adding a tabular report

The current families are `ordinary`, `uk_company`, `panama_business`, `panama_residential_property`, `taiwan_business`, and `taiwan_manufacturing`. To add a report within one of them:

1. Choose a stable, language-neutral `report_id`.
2. Add a row to that family's catalogue view, including order, title, description, `as_of` or `period`, group, and profile kind.
3. Add ordered column rows with stable column ids, SQL-owned labels, alignment, value format, and at most the intended tree column.
4. Add the accounting query and normalize it in the family's row function: `core_report_rows`, `uk_company_report_rows`, `panama_report_rows`, or `taiwan_report_rows`.
5. Emit stable `row_key` values. Where the report is hierarchical, emit `row_kind`, account identity, preorder, and depth rather than embedding spaces in a label.
6. Add validation that fails conspicuously for missing setup, unsupported cases, incomplete mappings, or unavailable valuations.
7. Add SQL and PostgREST assertions for catalogue visibility, default dates, columns, exact cells, ordering, totals, and failure cases. Add browser coverage when the interaction differs, not to retest the arithmetic.

Use `njord.report_payload()` and the text/number cell helpers instead of constructing a subtly different JSON shape. Keep exact values in PostgreSQL numeric form and include the lossless display representation expected by the generic decoder.

Use the shared dated helpers. Pack reports should obtain their default period through `report_periods` and `njord.report_default_period()`. Choose the conversion contract explicitly: stock reports normally value the closing balance in the reporting currency effective at the report date; the generic flow reports fix the destination currency at period end and apply posting-date rates. `report_postings` instead resolves both destination and rate at each transaction date. Reuse the policy of the report family being extended, never the Book's current-currency cache or a copied “latest rate” query. A report using `report_postings` must reject, split, or normalise a period that crosses a reporting-currency change before summing values.

Do not make the report available by inspecting a Book name, account name, or currency alone. Add it to the correct explicit profile. Personal Books always receive the ordinary reports; pack reports appear only when SQL says the configured profile is ready.

## Adding a bar chart

The existing Elm renderer accepts one series of normalised bars. Add chart metadata with `report_id`, `chart_order`, stable `chart_id`, title, value label, and format, then emit ordered points with the same chart id, label, exact value, and suffix.

At present `report_bar_charts` is composed generically, while the point-producing branch in `api.report_page()` explicitly emits Net Worth history. A new chart therefore needs a SQL extension to that point compositor, or a prior refactor to a generic point source. It should not need new Elm if it remains a single-series bar chart. Multiple series or a different visual form would require a new generic display contract.

## Jurisdiction pack structure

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

## Pack integration points

A wholly new pack is not yet plug-in discovery. It requires deliberate edits to the following SQL composition points:

- insert its file in `sql/njord.sql` after `valuation-sources.sql` and before `jurisdictions.sql` and `api.sql`;
- extend `jurisdictions.sql` with its eligible reporting assets, profile projection, and serialized/deferred triggers;
- union its catalogue and columns into `report_catalog` and `report_columns` in `api.sql`, and compose any chart definitions into `report_bar_charts`;
- add any normalised periods to `report_periods`;
- add explicit branches to `njord.report_rows()`, `njord.report_profile_available()`, and `njord.report_pack_validation_messages()`;
- compose its Book components in `api.book_page()`;
- add intended editor-writable tables to `njord.rw_table_catalog` in `book-database.sql`; and
- make its API functions subject to the expected RO/RW/Admin grant profile, including Admin-only `configure_*` routines.

Explicit registration prevents a jurisdiction from becoming active because a table exists. “One SQL file per pack” describes ownership, not automatic discovery.

The current Book settings screen decodes UK, Panama, and Taiwan component types explicitly in Elm. A new pack with a new settings layout therefore needs presentation wiring in Elm today, although all eligibility, options, validation, and mutation policy remain SQL-owned. Generalizing settings into a SQL-defined form schema is possible future work; it has not been implemented.

## Labels and translation

Use stable ids for stored facts and joins. User-visible common vocabulary belongs in `presentation.sql`, with `en-GB`, `es-PA`, and `zh-TW` values on the same semantic-key row. The completeness check must continue to pass before a locale is enabled.

Report catalogues are not locale-indexed: core, UK, and Panama reports are English, while Taiwan report text is Traditional Chinese. A new pack must declare its supported report language and keep every title, group, column, validation message, and textual cell in SQL. Multilingual reports require a locale-aware SQL contract with fallback and completeness checks; Elm must not contain a separate translation table.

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

The UK, Panama, and Taiwan outputs are preparation schedules. A filing layer would require immutable approved periods, official schemas and validation, reproducible artefacts, submission evidence, and versioned rules derived from the same SQL facts.

## Schema evolution

Fresh-database loaders and upgrade migrations serve different purposes. Update the loader so a new Book receives the complete current product. For a released installation, append the corresponding control or Book migration, advance the matching value in `scripts/schema-versions`, and leave every applied migration's filename and checksum unchanged. `scripts/migrate-database` applies one file and its ledger row in a single transaction; the cluster-wide `scripts/migrate-databases` path then recomputes Book grants.

Version 1 is the first supported production baseline. Current schema versions are control 2 and Book 4. Once a schema has held real data, use migrations or a verified restore; fresh loaders are not an upgrade mechanism.
