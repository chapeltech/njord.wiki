# SQL Report and Presentation Model

Njord does not ask Elm to know what a Balance Sheet looks like. PostgreSQL supplies the report's identity, parameters, columns, rows, hierarchy, values, warnings, and optional chart metadata. Elm has generic renderers for the shapes it understands.

The same rule applies to pages more broadly. SQL returns not just records but a complete view model: field choices, labels, validation state, stable row identities, order, and the facts needed to decide which operations are valid.

## Page-component contract

Every canonical page function returns `SETOF api.page_component`:

| Field | Purpose |
| --- | --- |
| `component` | Stable discriminator such as `page_context`, `account_row`, or `report_column` |
| `row_order` | Cross-component and within-component ordering |
| `row_key` | Stable identity for decoding and DOM updates |
| `payload` | Component-specific JSON data |

This avoids a single enormous nullable record while preserving one database call as the page boundary. `api.accounts_page()`, for example, supplies the page context and the complete ordered account tree. `api.ledger_page()` supplies its context, account choices, transaction rules, and ledger rows. The client must not fetch fragments independently and reconstruct the accounting meaning.

Every Book-local page includes its Book-local shell components. A direct or new-tab route also loads the control shell, because Book discovery and global Admin state belong to the control database. The gateway and Elm merge those independently authoritative streams without calculating accounting facts.

## Generic report contract

Three composed SQL views define report presentation:

| SQL object | Defines |
| --- | --- |
| `report_catalog` | Report id, order, title, description, parameter kind, group, and profile kind |
| `report_columns` | Column id and order, label, alignment, value format, and whether it is the tree column |
| `report_bar_charts` | Chart id and order, title, value label, and value format |

The public views combine `core_`, `uk_`, `panama_`, and `taiwan_` definitions. Catalogue membership is data. `njord.report_profile_available()` decides whether the active Book has the explicit profile and required setup; Elm receives only cards that are actually available and merely groups them by `report_group`.

`api.report_page()` resolves the report and effective dates, then emits:

- `report_definition` for catalogue metadata and reporting asset;
- ordered `report_column` components;
- normalised `generic_report_row` components;
- optional `bar_chart_definition` components; and
- normalised `bar_chart_point` components.

A row payload has a `row_kind`, stable identity, `depth`, and an array of cells. Each cell names its column and carries text or a number, exact display text, and an optional suffix such as a currency or commodity. Sending editable and report decimals as text where lossless display matters avoids converting a PostgreSQL `NUMERIC` through JavaScript floating point.

SQL also emits group, account, subtotal, and total rows in the desired order. A column marked `tree_column` receives the row's depth; Elm applies a visibly significant 2.5 rem indentation per level. Balance Sheet, Net Worth, and Profit & Loss therefore share one renderer despite having hierarchical output.

Value formats such as `text`, `number`, `quantity`, `date`, and `percent`, together with alignment, are renderer metadata rather than report-specific Elm branches; chart metadata also uses `money`. The current chart renderer handles a single series of bars, including negative values and an unavailable value. Net Worth supplies twelve chronological month-end points ending at the selected as-of date.

There is one implementation wrinkle worth stating plainly: chart definitions are generic, but the current SQL point branch in `api.report_page()` is specifically the Net Worth history source. A second single-series chart can reuse Elm unchanged, but its SQL point source must still be added to the report-page compositor or generalized there first.

## Dates, periods, and currencies

Reports declare either `as_of` or `period` parameters. Ordinary reports default to the current date or current calendar year. Pack periods are normalised through `report_periods`; `njord.report_default_period()` selects a period containing the reference date, otherwise the most recent past period, otherwise the nearest future period.

Currency conversion is SQL policy, but the report contract determines its dates. Stock reports value closing balances in the reporting currency effective at the report date. Generic Profit and Loss and Cash Flow reports fix the destination currency at period end, then obtain each posting's rate at its transaction time. The shared `report_postings` view resolves both destination and rate at the transaction time; jurisdiction reports using it can therefore combine unlike destination currencies if a selected period crosses a reporting-currency change. Such reports must reject, split, or explicitly normalise that period. Missing valuations produce validation messages and null values rather than guessed rates.

Readiness and report correctness are also SQL output. Core validation checks such matters as missing cash-account classification or missing valuations. Pack validators report incomplete mappings, unsupported scopes, or absent periods. Elm displays those messages; it does not infer whether a working paper is complete.

## SQL-owned vocabulary

The shared `sql/presentation.sql` is loaded in both control and Book databases. It defines:

- `presentation.locales`, including fallback, enabled/complete state, and flag;
- `presentation.messages`, keyed by locale and stable semantic key;
- `presentation.resolve_locale()`, which resolves an explicit locale or the first `Accept-Language` choice; and
- `presentation.text()`, which follows the fallback chain.

The three current locales are `en-GB`, `es-PA`, and `zh-TW`, represented by the UK, Panama, and Taiwan flags. Source vocabulary is written as one row per semantic key with its three translations side by side, then unpivoted into `presentation.messages`. This makes a missing or semantically mismatched translation easier to spot than three distant dictionaries. A final completeness check enables Spanish and Traditional Chinese only when they contain every English key.

`api.presentation_catalogue()` returns the enabled language choices and one resolved `presentation` component for every semantic key. The browser stores only the chosen language in `localStorage`, sends it as `Accept-Language`, and performs direct key lookup plus placeholder substitution. With no stored choice, Spanish browser languages resolve to `es-PA`, Chinese to `zh-TW`, and everything else to `en-GB`. SQL falls back to `en-GB` for unsupported input.

Stable facts are never translated: Book and account ids, report ids, classification keys, and join values remain unchanged. Display text is separate. A missing key is deliberately visible as its semantic identifier rather than being silently replaced with an English string embedded in Elm.

## Current translation boundary

The common interface vocabulary—navigation, forms, headings, actions, statuses, accessibility text, errors, and chart phrases—is available in all three locales through `presentation.messages`.

Report catalogues and column labels are also SQL-owned, but they are not presently locale-keyed. Core, UK, and Panama report metadata is stored in English; the Taiwan catalogue, columns, validation text, and textual cells are stored in Traditional Chinese. Changing the browser language does not translate those report-specific rows. Some reference-table option labels and literal domain validation messages have the same limitation. The key-parity check proves that each `presentation.messages` catalogue is complete; it does not claim that every other SQL-owned string has three versions. This is an implemented limitation, not work that Elm should paper over. Full multilingual reports would require locale-aware SQL catalogue and row-label contracts, with the same explicit fallback and completeness discipline.

Likewise, Book-pack settings currently use pack-specific component types that Elm explicitly decodes and lays out. Their labels come from the SQL presentation catalogue, while their form geometry remains client presentation. A future generic form renderer could make that layout SQL-defined too, but it is not the present implementation.

## Extension boundary

An additional tabular report that fits the normalised rows, cells, formats, and optional tree depth needs SQL catalogue, column, row, validation, and dispatch definitions; it does not need a report-specific Elm view. A new single-series bar chart can use the existing Elm chart once SQL emits its definition and points.

A genuinely new visual grammar—multiple chart series, a network diagram, or a filing-form facsimile—would require a new generic component contract and one corresponding Elm renderer. The accounting calculation and all labels would still belong in SQL. “Elm is display only” does not mean Elm contains no code; it means the code renders declared structures rather than owning their business meaning.
