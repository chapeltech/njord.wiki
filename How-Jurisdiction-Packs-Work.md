# How Jurisdiction Packs Work

Njord's core ledger knows universal accounting facts: accounts, balanced postings, assets, dates, invoices, allocations, evidence, and valuations. It does not know that a company is British because its currency is sterling, or that an expense is deductible because its account has a suggestive name.

A *jurisdiction pack* adds an explicit legal and reporting context to one Book. The shipped packs cover a deliberately bounded UK company workflow, a generic Panama business with an optional residential-property extension, and a Taiwan business with an optional injection-moulding extension.

They are SQL products, not front-end modes. Each pack owns its profile tables, reference classifications, mappings, validators, report definitions, rows, Book-page components, and setup mutation. Elm renders the components supplied by PostgreSQL and contains no tax rates, filing thresholds, jurisdiction list, or report formulae.

## Four layers, one source of money

It helps to distinguish four layers:

| Layer | Contains | Does not do |
|---|---|---|
| Ledger | Balanced transactions and account postings | Infer legal or tax treatment |
| Profile and periods | Entity identity, selected regime, explicit reporting dates | Prove legal eligibility or obligations |
| Mappings and evidence | Classification of accounts or linkage of documents to postings | Replace posted amounts |
| Reports | Derived statements, checks, and working-paper subtotals | Freeze, sign, submit, or acknowledge a filing |

The ledger remains authoritative for monetary amounts throughout. A uniform-invoice row, reportable-payment row, trade invoice, or equipment record must point back to an appropriate posting. Pack-specific triggers protect those links when either the metadata or the underlying ledger is edited.

## Availability is explicit

Choosing a reporting currency does not opt a Book into a country pack. Nor do its title, account names, owner, network location, or available SQL modules.

The Book must have an entity type which permits business packs, the required reporting currency, and an explicit profile row. Current Book-page availability is:

| Pack | Book prerequisite | Activation |
|---|---|---|
| UK company | Company entity; GBP reporting | Save a UK company profile and accounting period |
| Panama business | Business-capable entity; PAB or USD reporting | Save a Panama profile and fiscal period |
| Panama residential property | Ready Panama business | Explicitly enable the extension and add a property |
| Taiwan business | Business-capable entity; TWD reporting | Save a Taiwan profile and fiscal period |
| Taiwan manufacturing | Ready Taiwan business | Explicitly enable the extension |

The setup functions create or repair the five standard root accounts—Assets, Liabilities, Equity, Income, and Expenses—and store the profile and first period atomically. A VAT-registered UK setup also selects or creates its required VAT control account. The functions do not invent the remaining detailed chart, registrations, tax treatments, obligations, invoices, inventory, assets, filing dates, or figures.

This prevents the error in which a new household Book denominated in USD appears to be a Panamanian business merely because a Panama pack is installed.

## Ready does not mean correct

Njord uses readiness predicates to decide whether to expose a report family. “Ready” has a narrow software meaning: the minimum structural prerequisites for that report exist.

For example:

- the UK predicate requires the profile, a standard account hierarchy, at least one period, and a VAT control account when the company is VAT registered;
- Panama business reports require a profile and period, while property reports additionally require the extension and at least one property; and
- Taiwan requires its TWD root hierarchy, profile, and period; manufacturing reports additionally require the manufacturing profile.

Readiness does **not** certify that:

- the selected regime applies;
- all transactions have been entered;
- a mapping is legally correct;
- every relevant account has been mapped;
- an effective rate or deadline is current;
- a return is complete; or
- a report has been approved or filed.

Those are different assertions. The report page also emits validation messages for its selected dates and data. Treat the messages as part of the working paper, not as decorative warnings.

## Mappings are purpose-specific

The five broad account classes—Asset, Liability, Equity, Income, and Expense—are not a tax system. Packs therefore use stable, explicit mapping tables.

The UK pack classifies accounts independently for statutory statements, Corporation Tax, and VAT. Panama separates income-tax, ITBMS, and property repair/capital mappings. Taiwan separates income tax, business tax, and manufacturing cost categories.

This means one Expense account can be:

- presented under administrative expenses in statutory accounts;
- treated as disallowable in an income-tax working paper; and
- mapped as a purchase with blocked input tax in an indirect-tax working paper.

No one classification is derived from another. The approach costs a little configuration and gains auditability, translation safety, and honest handling of exceptions.

PostgreSQL checks that a mapped account is a real posting account and has a compatible broad type. It also prevents later account or reference-data edits from invalidating existing mappings. These constraints prove internal consistency, not the external legal conclusion.

## Periods and report dates

Country reports use explicit, non-overlapping accounting or fiscal periods. When a report opens, shared SQL chooses a default period by a stable policy: the period containing the reference date, otherwise the latest past period, otherwise the nearest future period.

The report still shows validation when the selected range does not match what the particular working paper expects. A UK statutory P&L, for example, expects an exact configured accounts period. The current UK Corporation Tax working paper warns that a period longer than twelve months must be split before computation.

Dates are inclusive calendar-day boundaries. Historical currency conversion uses the Book's effective reporting currency and the latest available rate at the posting date; changing today's reporting currency does not reinterpret earlier reports.

## What each pack actually ships

### UK company preparation

The supported computational envelope is a standalone private company limited by shares, using FRS 105, reporting in GBP, ordinary accrual accounting, and—where applicable—the standard VAT invoice scheme. Other profile values can be stored, but affected reports warn that the configuration is unsupported rather than manufacturing plausible results.

The pack supplies:

- statutory Profit & Loss and Balance Sheet preparation schedules;
- a statement of changes in equity and notes checklist;
- Corporation Tax and nine-box VAT working papers;
- VAT detail;
- fixed-asset and director-loan schedules; and
- aged debtors and aged creditors.

It does not produce filing-ready Companies Act accounts, iXBRL, CT600, MTD submissions, authority acknowledgements, or amendments. It also omits significant tax-computation areas documented on the report, including losses, group relief, chargeable gains, R&D relief, and several rate-dependent rules.

### Panama business and residential property

The generic pack records legal identity, RUC/DV, municipality, fiscal periods, selected registrations, control accounts, third parties, reportable payments, and dividend distributions. It supplies income-tax, Form 20, Form 43 threshold, dividend, compliance-calendar, and ITBMS working papers.

The optional property extension adds properties, units, tenants, leases, property-tax assessments and instalments, and explicit repair-versus-capital mappings. It supplies a rent roll, property Profit & Loss, property-tax schedule, and repairs-versus-capital review.

Effective-dated policy values are review prompts. They do not decide whether a registration, exemption, threshold, lease treatment, filing, or deadline applies. The outputs are not DGI forms or submissions.

### Taiwan business and injection moulding

The core pack records legal identity and Unified Business Number, fiscal and business-tax periods, ledger-linked uniform invoices, withholding evidence, trade invoices, and income-tax and business-tax mappings. Its reports cover the 401 business-tax working paper, uniform invoices, profit-seeking-enterprise income-tax review, withholding, a compliance calendar, and trade ageing.

The optional manufacturing extension adds inventory items and movements, bills of materials, machines, moulds, production runs, yields, and links from production activity to authoritative material, labour, overhead, and completion postings. Its reports cover inventory rollforward, direct material usage, production cost, yield, product margin, and equipment.

The Taiwan report catalogue, headings, messages, and textual cells are in Traditional Chinese (Taiwan). The outputs support bookkeeping and review; they are not official Forms 401, income-tax returns, electronic cost schedules, or legal conclusions.

## Warnings and unmapped activity

The pack reports deliberately fail visibly:

- UK statutory, Corporation Tax, and VAT reports count missing mappings and warn about unsupported schemes, foreign-denominated activity, period mismatch, and missing controls.
- Panama income-tax reports show unmapped income and expense as review rows excluded from the tax subtotal; ITBMS reports warn when relevant activity is excluded.
- Taiwan income-tax reports warn in Traditional Chinese that unmapped activity is outside the subtotal; manufacturing reports require the extension and, for useful schedules, inventory data.

Do not “fix” a warning by choosing the first mapping that makes it disappear. Resolve the underlying accounting fact, gather evidence, then select the treatment which can be defended.

## A sound setup sequence

1. Create the Book with the correct entity type and reporting currency.
2. Build a chart of accounts which reflects the real activity.
3. Save the jurisdiction profile and an explicit period.
4. Add any required control accounts, parties, documents, or operational records.
5. Map active posting accounts independently for each reporting purpose.
6. Enter and reconcile the ledger before reviewing tax working papers.
7. Open each report for the intended period and resolve every validation message.
8. Export or share the schedules with the person responsible for legal and tax judgement.

If facts change, change the facts and mappings transparently. The value of a working paper lies in showing its basis, not merely producing a plausible total.

## The filing boundary

Njord currently prepares reports. It does not file them.

A genuine filing layer would need to freeze an approved period, generate the exact current authority artefact, validate its taxonomy and rules, authenticate to the authority, submit it, store the acknowledgement, support amendments, and preserve the immutable filed version. A live SQL report is not such an artefact, even when every visible check passes.

Use the shipped packs to maintain better books, expose missing classifications, and produce reproducible schedules. Confirm applicability, treatments, dates, and final forms with an appropriately qualified adviser or the responsible authority.

Continue with the specific [UK Company Pack](UK-Company-Pack), [Panama Business and Property Pack](Panama-Business-and-Property-Pack), or [Taiwan Business and Manufacturing Pack](Taiwan-Business-and-Manufacturing-Pack).
