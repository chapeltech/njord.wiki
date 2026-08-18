# Country Pack Scope Matrix

Country packs extend one Book; they do not change the meaning of the core ledger. Activation is explicit, and reporting currency alone never selects a jurisdiction.

## Availability and activation

| Pack | Entity prerequisite | Reporting currency | Explicit activation | Additional extension |
|---|---|---|---|---|
| UK company | Company | GBP | UK profile plus at least one accounting period | None |
| Panama business | Any entity type which permits business packs | PAB or USD | Panama profile plus at least one fiscal period | Residential property, enabled explicitly |
| Taiwan business | Any entity type which permits business packs | TWD | Taiwan profile plus at least one fiscal period | Injection moulding, enabled explicitly |

Business-capable entity types are sole trader, partnership, company, charity, trust, and other organisation. A household Book is not silently treated as a business. The setup mutation may change an unconfigured household Book to the entity implied by the chosen profile; it does not infer that profile from currency, title, or existing account names.

Every setup creates or repairs the five standard root accounts—Assets, Liabilities, Equity, Income, and Expenses—but does not invent a complete chart below them.

## Implemented accounting scope

| Capability | UK | Panama | Taiwan |
|---|---|---|---|
| Explicit legal/business identity | Company identity, company number, UTR, VAT details, office and incorporation facts | Legal identity, RUC/DV, legal form, municipality, address and registration facts | Legal identity, UBN, legal form, responsible person, address and registration facts |
| Explicit periods | Non-overlapping accounting periods | Non-overlapping fiscal periods | Fiscal periods and business-tax periods |
| Financial-statement mappings | UK statutory headings | Core accounts remain available; property mappings add property P&L groupings | Core accounts remain available; manufacturing mappings add cost categories |
| Income-tax mappings | Corporation Tax treatments independent of statutory mappings | Taxable, deductible, excluded, fractional, and review treatments | Taxable, deductible, excluded, fractional, and review treatments |
| Indirect-tax mappings | Standard invoice VAT working-paper behaviours | ITBMS behaviours and control check | Business-tax treatment on ledger-linked uniform invoices |
| Trade invoices and settlement | Generic parties, invoices, allocations, aged debtors and creditors | Generic trade model remains available | Generic trade model plus combined ageing report |
| Specialist evidence | VAT detail, fixed-asset and director-loan classifications | Third-party payments, distributions, deadlines; optional property/lease/tax records | Uniform invoices and withholding; optional inventory/BOM/run/equipment records |
| Language of specialist reports | English | English | Traditional Chinese (Taiwan) |

## Supported computational envelope

The UK pack is intentionally narrow: a standalone private company limited by shares, FRS 105 micro-entity accounts, ordinary accrual accounting, GBP reporting, and—if registered—the standard VAT invoice scheme. The database can retain some other profile values, but reports warn rather than pretend to support an unimplemented regime.

The Panama pack is a generic bookkeeping and review pack. Its effective-dated rates, thresholds, and deadlines are configured policy prompts. The optional property layer covers residential properties, units, tenants, leases, deposits, property-tax assessments, and repair-versus-capital review without becoming property-management or legal-advice software.

The Taiwan pack combines ordinary small-business evidence with an optional injection-moulding production layer. That layer connects quantities and operational records to authoritative ledger postings; it does not replace inventory accounting with a disconnected factory database.

## Browser coverage

The Book page configures each base profile, its first period, and the optional Panama property or Taiwan manufacturing switch. Current browser support is deliberately smaller than the SQL model:

| Area | Book-page editor | SQL-supported detail |
|---|---|---|
| UK | Profile, one period, VAT control setup | Further periods, mappings, parties, invoices, allocations, evidence, and classifications |
| Panama | Profile, one period, property-extension switch | Mappings, policies, registrations, third parties, payments, dividends, deadlines, properties, units, tenants, leases, assessments, and instalments |
| Taiwan | Profile, one period, manufacturing switch | Tax periods, mappings, invoices, withholding, parties, allocations, inventory, BOM revisions, production runs, movements, equipment, and posting links |

These deeper tables are production schema, not demo data, but most currently require direct SQL. PostgreSQL constraints and triggers apply to direct writes just as they do to the Web UI. The packaged appliance exposes no end-user network SQL service, so this is presently an operator or development path rather than a complete remote-user workflow.

## Output boundary

| Pack | Njord produces | Njord does not produce |
|---|---|---|
| UK | Statutory-account preparation schedules, tax working papers, VAT detail, and supporting schedules | Approved statutory accounts, iXBRL, CT600, VAT MTD submissions, acknowledgements, or amendments |
| Panama | Income-tax, information-return, dividend, ITBMS, calendar, and property review schedules | DGI forms, filings, legal eligibility decisions, or payment instructions |
| Taiwan | Business-tax, income-tax, invoice, withholding, ageing, production, cost, and equipment schedules | Official Forms 401, income-tax returns, electronic submissions, or legal conclusions |

No “Ready” state crosses this boundary. Readiness means that the minimum structural prerequisites exist; a report's validation messages, unmapped activity, unsupported regimes, missing evidence, and professional judgement still matter.

See [How Jurisdiction Packs Work](How-Jurisdiction-Packs-Work) for the shared design, then the [UK](UK-Company-Pack), [Panama](Panama-Business-and-Property-Pack), or [Taiwan](Taiwan-Business-and-Manufacturing-Pack) chapter for the exact workflow and report inventory.
