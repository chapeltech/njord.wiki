# Current Limitations

Njord provides a constrained double-entry ledger, a multi-Book appliance, generic reports, external valuation acquisition, and three jurisdiction working-paper packs. The following limits apply to the current implementation.

## Report limitations

### Post-tax Balance Sheet adjustments need not balance

The generic Balance Sheet's **Pre-tax** column is the posted, currency-converted ledger position. **Post-tax** applies each account's `pretax` factor independently. Unless those factors describe a complete balanced adjustment, displayed Assets can differ from displayed Liabilities plus Equity.

The ledger remains balanced. Treat the adjusted column as an estimate, not a formal Balance Sheet. A formal adjustment requires balanced postings or another SQL contract that proves the adjusted equality.

### Generic Cash Flow uses account-class mapping

The generic Cash Flow report starts from the explicit `cash_accounts` classification. New `bank` and `cash` accounts are added automatically, but any non-placeholder Asset account may be classified explicitly. Income and Expense counterparts are Operating, Liability and Equity counterparts are Financing, and other Asset counterparts are Investing.

This rule misclassifies some conventional cash flows. A customer receipt credited to Accounts Receivable has an Asset counterpart and therefore appears as Investing rather than Operating. Review the underlying entries before external use. A standards-oriented statement requires explicit cash-flow mappings or an indirect-method model.

### Net Worth history can cross reporting currencies

Each historical point uses the reporting currency effective on its date, while the chart displays the suffix effective at the selected end date. A reporting-currency change inside the twelve-month window can therefore produce bars in unlike currencies under one suffix.

Select a period within one reporting-currency regime. A future chart contract should convert every point into one presentation currency or mark the transition explicitly.

### Jurisdiction period reports can cross reporting currencies

Jurisdiction reports built on `report_postings` convert each posting into the reporting currency effective on its transaction date. A selected period spanning a reporting-currency change can therefore sum unlike destination currencies. Keep each pack period within one reporting-currency regime until these reports reject, split, or normalise transitions explicitly.

## Period finalisation

Accounting and fiscal period statuses do not freeze the ledger. Historical reports are live queries, so a backdated posting changes an earlier report. Njord has no immutable close, approval identity, versioned filing artefact, controlled reopening, or amendment ledger.

Retain reviewed exports and tested whole-cluster backups. Repeat the [Period-End Procedures](Period-End-Review) after retrospective changes.

## Reconciliation scope

Reconciliation records one state per posting: an unreconciled marker is present or absent. New postings are unreconciled, and changing a posting's account or amount reopens it.

The current workspace does not model statement sessions, opening and closing statement balances, cleared status, imported statement lines, matching suggestions, or an unexplained difference. It supports posting review but does not by itself prove a complete statement reconciliation.

## Browser coverage

The Web UI covers Book lifecycle and access, account hierarchy, register and Journal entry, reconciliation, core reports, language selection, valuation-source configuration, and initial country-pack setup. The following production models lack complete browser editors:

- vendors, expense evidence, parties, trade invoices, and allocations;
- additional country periods and most statutory or tax account mappings;
- Panama registrations, policies, third-party payments, dividends, deadlines, properties, units, tenants, leases, assessments, and instalments; and
- Taiwan business-tax periods, uniform invoices, withholding, inventory, bills of materials, production runs, movements, and equipment.

These models remain available through authorised SQL and pack procedures. The appliance exposes no network SQL endpoint, so this is currently a trusted-operator or development path. The Book page edits one initial period for each pack.

Book cards currently open the combined settings and access-control page, whose access component requires Book Admin. An RO or RW member can receive an authorisation error after selecting an otherwise permitted Book. `/?page=accounts&book=HANDLE` opens that member's accounting workspace directly. This is a browser-routing defect, not an accounting-access restriction.

## Jurisdiction output boundaries

### United Kingdom

The supported envelope is a standalone private company limited by shares using FRS 105 micro-entity accounts, accrual accounting, GBP, and standard invoice VAT where registered. Njord does not generate approved Companies Act accounts, iXBRL, CT600 XML, VAT Making Tax Digital submissions, acknowledgements, amendments, signatures, or taxonomy validation.

The Corporation Tax working paper omits rate calculation, marginal relief, losses and group relief, chargeable gains, research and development relief, close-company loan charges, and accounting-period splits. The fixed-asset schedule is account-level rather than a per-asset depreciation and capital-allowance register.

### Panama

Rates, thresholds, and deadlines are configurable review policy. The schedules are not DGI forms or submissions. The base profile permits sole traders, but **Panama Corporate Income Tax Working Paper** applies a configured corporate-rate policy and is not an applicable sole-trader computation. The residential-property extension provides accounting records, not property management or legal analysis.

### Taiwan

The Traditional Chinese reports are working papers rather than official Forms 401, income-tax returns, electronic cost schedules, or submissions. The manufacturing layer requires explicit inventory movements, bills of materials, cost allocations, and production records; it does not infer them from ledger descriptions.

Across all packs, **Ready** means that minimum database prerequisites exist. It does not mean complete, approved, legally applicable, or filed.

Panama and Taiwan period validation currently requires only that a configured period overlap the selected range, not that one period contain it completely. Keep each selection inside one configured period. A range spanning period boundaries can otherwise proceed under incomplete or single-policy context.

## Valuation acquisition and asset accounting

`njord-price` can acquire typed market and property observations from Twelve Data, MarketData.app, the European Central Bank, Interactive Brokers, UK House Price Index data, and the open comparable-sales model. Book Admins configure each target's provider, field, units, scale, currency treatment, and freshness on the Book page.

Acquisition remains explicit. `njord-price sync --book HANDLE` reads the due requirements from SQL, uses only the configured provider, and writes the complete acquired batch in one transaction. It performs no fallback and has no background scheduler. `--dry-run` writes nothing but still contacts providers and may consume quota.

The separate `manual` CLI backend prints a typed observation but cannot currently ingest it into a Book or participate in synchronisation. Recording a licensed commercial estimate or professional valuation therefore requires an authorised SQL path until a supported manual-ingestion command exists.

Njord does not invert or triangulate missing rates, post unrealised gains, or create depreciation, amortisation, loan schedules, accruals, or closing entries. Provider availability, credentials, quotas, licences, and cache retention remain operator concerns. The open property model is an inspectable estimate based on public England and Wales data, not a portal AVM or professional valuation.

## User and deployment scope

Hosted authentication is invitation-only GitHub OAuth. Njord has no Google login, email/password, passkeys, enterprise OpenID Connect, or account-recovery workflow. Demonstration mode is unauthenticated and must remain local.

Display language is the only user preference: English (`en-GB`), Spanish (`es-PA`), or Traditional Chinese (`zh-TW`). Theme, density, and independent date, number, and currency locale settings are not implemented. User-entered account names and identifiers are not translated.

The installation has one control database and one physical database per Book, with no consolidated or eliminations report across Books. PostgreSQL is socket-only inside the appliance. Any future network SQL service must use GSSAPI or mutual TLS rather than passwords.

Docker log rotation is not configured by the supplied Compose file. The operator must apply bounded logging and prevent OAuth query strings and secrets from entering logs.

The gateway and lifecycle broker currently run on Node.js. Replacing them with Haskell remains an engineering objective; the replacement must preserve the existing HTTP, OAuth, privilege, and lifecycle boundaries. `njord-price` is already Haskell and does not move accounting policy out of SQL.

## Excluded product areas

Njord does not provide:

- payroll or benefits processing;
- tax or legal advice;
- filing-agent or authority-portal functions;
- document storage, optical character recognition, invoice scanning, or malware analysis;
- bank-feed aggregation or automatic categorisation;
- intrusion detection or host and nginx monitoring; or
- a substitute for off-host backups, restore rehearsals, and competent review.

See [Jurisdiction Pack Scope](Country-Pack-Scope-Matrix), [Security Architecture](Security-and-Trust-Boundaries), and [System Architecture](Architecture-and-SQL-Authority) for the corresponding positive contracts.
