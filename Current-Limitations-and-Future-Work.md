# Current Limitations and Future Work

Njord is already a constrained double-entry ledger, multi-Book appliance, generic reporting engine, and set of three country working-paper packs. It is not finished accounting-office infrastructure. This page records the boundary plainly so that a polished report is not mistaken for a promise the software does not make.

## Material report limitations

### The Post-tax Balance Sheet can cease to balance

The generic Balance Sheet's **Pre-tax** column is the posted, currency-converted ledger position. Its **Post-tax** column applies each account's `pretax` factor independently. If those factors are not all one—or are not designed as a complete balanced adjustment model—the displayed Assets side can differ from Liabilities plus Equity.

The underlying ledger remains balanced. Do not treat the adjusted column as a formal balance sheet without independently reconciling the factors. A future design should either express complete adjustment journals, present the result under a less misleading name, or prove a balancing contract in SQL.

### Generic Cash Flow uses a mechanical classification

The current report starts from movement in accounts marked `bank` or `cash` and classifies the counterpart postings. Income and Expense counterparts are Operating; Liability and Equity counterparts are Financing; other Asset counterparts are Investing.

That rule is transparent but not a complete cash-flow-accounting model. In particular, a customer receipt which credits Accounts Receivable has a non-cash Asset counterpart and is shown as Investing, although a conventional statement would normally treat the collection as Operating. Use the report as a movement diagnostic, review the underlying entries, and do not present it externally without adjustment. A stronger design needs explicit cash-flow mappings or a defensible indirect-method model in SQL.

### A Net Worth history can contain unlike currencies

Each historical chart point uses the reporting currency effective at that point. The chart displays one currency suffix derived from the selected end date. If the Book changed reporting currency during the twelve-month window, earlier and later bars are therefore denominated differently but look as though they share one unit.

Use a window wholly within one reporting-currency regime. A future chart contract should normalize every point into one selected presentation currency or visibly break and label the series at currency transitions.

## Period end is review, not closure

Accounting and fiscal periods have statuses, but Njord does not currently freeze an approved period or prohibit later ledger edits. A historical report is a live query: changing an old posting changes the report.

This keeps development and correction straightforward but is insufficient for approved accounts and filed returns. Immutable close, approval identity, versioned artefacts, controlled reopening, and a durable audit of amendments belong in a future finalisation layer. Until then, retain reviewed exports and tested whole-cluster backups, and repeat the [Period-End Review](Period-End-Review) after retrospective changes.

## Reconciliation is intentionally small

Reconciliation currently records one fact per posting: unreconciled marker present, or reconciled marker absent. New postings are unreconciled; changing a posting's account or amount reopens it. The workspace may filter by account.

It does not yet model a bank-statement session, statement opening and closing balances, cleared-versus-reconciled intermediate state, imported statement lines, matching suggestions, or an unexplained difference. It also does not put an `R` column in the account register. The current workflow is useful for marking reviewed postings, not for proving a complete statement reconciliation on its own.

## Browser coverage trails the database model

The Web UI covers Book lifecycle and access, account hierarchy, register and Journal entry, reconciliation, core reports, language selection, and initial country-pack setup. Several production SQL models do not yet have full browser editors:

- generic vendors, expense evidence, parties, trade invoices, and allocations;
- additional country periods and most statutory or tax account mappings;
- Panama registrations, policies, third-party payments, dividends, deadlines, properties, units, tenants, leases, assessments, and instalments; and
- Taiwan business-tax periods, uniform invoices, withholding, inventory, BOMs, production runs, movements, and equipment.

These can be populated through correctly authorised direct SQL or pack procedures, with constraints and triggers still enforcing integrity. The current appliance deliberately exposes no network SQL endpoint, so remote SQL access is not yet a supported deployment interface.

The Book page currently edits one initial period for each pack. Advanced period management is SQL-only.

There is also a current navigation defect for collaborators: every card on the Books page opens the combined Book-settings and ACL page, while its ACL component correctly requires Book Admin. An RO or RW member can therefore receive an authorisation error after clicking a Book they are entitled to use. Opening `/?page=accounts&book=HANDLE` reaches the permitted accounting workspace, but the card should route non-Admins there automatically. This is a browser-routing bug, not an intended restriction on RO/RW access.

## Country packs prepare; they do not file

### United Kingdom

The supported envelope is deliberately narrow: a standalone private company limited by shares, FRS 105 micro-entity accounts, accrual accounting, GBP, and standard invoice VAT where registered. Njord does not generate approved Companies Act accounts, iXBRL, CT600 XML, VAT MTD submissions, acknowledgements, amendments, signatures, or taxonomy validation.

The Corporation Tax working paper omits material regimes including effective-dated rate calculation, marginal relief, losses and group relief, chargeable gains, R&D relief, close-company loan charges, and the split needed when a company accounting period exceeds twelve months. The fixed-asset schedule is account-level, not a complete per-asset depreciation and capital-allowance register.

### Panama

The pack's rates, thresholds, and deadlines are configurable review policy, not a legal rules engine. Its schedules are not DGI forms or submissions. The base pack permits business-capable entity types including sole traders, but currently exposes the report titled **Panama Corporate Income Tax Working Paper** and applies the configured corporate-rate policy. A sole proprietor must not rely on that naming or computation as an applicable return.

The residential-property extension is accounting support, not lease administration, tenant communications, legal compliance, or an automated repairs-versus-improvements decision.

### Taiwan

The Traditional Chinese reports are working papers, not official Forms 401, income-tax returns, electronic cost schedules, or submissions. The manufacturing layer records explicit operational facts and posting links; it does not infer inventory movements, BOM usage, cost allocation, or production yield from the general ledger.

Across all three packs, “Ready” means only that minimum database prerequisites exist. It never means complete, correct, approved, legally applicable, or filed.

## Valuation and asset accounting remain explicit

Njord stores commodity rates and account-level estimates but does not fetch market data, invert or triangulate missing rates, or post unrealised gains. It does not automatically generate depreciation, amortisation, loan schedules, accruals, or closing entries. Those entries require an accounting policy and explicit transactions.

A unique asset such as a house has one account-level dated estimate. A portfolio of interchangeable units can use commodity quantity and rates. Neither mechanism is a custody, trading, or price-discovery system.

## User and deployment scope

Hosted authentication currently means GitHub OAuth plus invitation-only admission. There is no Google, email/password, passkey, enterprise OIDC, or account-recovery workflow. Local demonstration mode is unauthenticated and loopback-only.

The only user preference is display language: English (`en-GB`), Spanish (`es-PA`), or Traditional Chinese (`zh-TW`). Theme, density, and independent date, number, and currency locale preferences are deferred. User-entered account names and business identifiers are not translated.

The appliance has one control database and one physical database per Book, but no consolidated or eliminations report across Books. PostgreSQL is socket-only inside the container. If network SQL is ever added, the architecture requires GSSAPI or mutual TLS rather than passwords.

The shipped Compose file does not configure Docker log rotation. The operator must set a bounded Docker logging policy or external collector and verify that OAuth query strings and secrets are not retained.

The same-origin gateway and lifecycle broker currently run on Node.js. Replacing those transport and process-supervision components with Haskell remains a future engineering goal. Such a replacement must preserve the present HTTP, OAuth, privilege, and lifecycle boundaries; it must not move accounting or tax logic out of SQL.

## Deliberately outside the product

Njord is not presently:

- payroll or benefits software;
- a tax or legal expert system;
- a filing agent or authority portal;
- document storage, OCR, invoice scanning, or malware analysis;
- bank-feed aggregation or automatic categorisation;
- intrusion detection or host/nginx monitoring; or
- a substitute for off-host backups, restore rehearsals, and competent review.

Future work should preserve the same dependency direction as current work: facts and authoritative rules in PostgreSQL; thin, generic rendering in Elm; transport and identity at the gateway. A feature should not be declared complete merely because the browser can draw it.

See the [Country Pack Scope Matrix](Country-Pack-Scope-Matrix), [Security and Trust Boundaries](Security-and-Trust-Boundaries), and [Architecture and SQL Authority](Architecture-and-SQL-Authority) for the corresponding positive contracts.
