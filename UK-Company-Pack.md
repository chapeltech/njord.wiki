# UK Company Pack

The UK pack turns a GBP company Book into a set of reproducible accounts-preparation and tax working papers. It does not turn Njord into Companies House or HMRC filing software. The ledger supplies every posted amount; the pack adds company facts, periods, explicit classifications, checks, and reports.

Its computational scope is intentionally narrow:

| Dimension | Supported case |
|---|---|
| Entity | Standalone UK private company limited by shares |
| Accounts | Company is eligible to use the FRS 105 micro-entities regime |
| Reporting currency | GBP |
| Accounting basis | Ordinary accrual accounting |
| VAT | Not registered, or standard invoice accounting for the VAT working papers |

Njord does not test whether a company is legally a micro-entity or whether it belongs to an ineligible group. Selecting FRS 105 records the preparer's conclusion; it is not evidence for it. Check the current [Companies House guidance on micro-entities](https://www.gov.uk/annual-accounts/microentities-small-and-dormant-companies) before relying on the pack.

The profile can store other legal forms, accounting frameworks, and VAT schemes. That is useful for truthful data capture and future extensions, but it does not extend the implemented calculations. Affected reports return a conspicuous unsupported-configuration message instead of plausible-looking figures.

## Setting up a company

Start with a Book whose reporting currency is **GBP**. On the **Book** page:

1. Set **Owner or entity** to **Company** and save the Book details.
2. In **UK company**, enter the legal name and an accounting period.
3. Leave the defaults of **Private company limited by shares** and **FRS 105 micro-entities regime** unless the facts say otherwise.
4. Choose **Not VAT registered** or **Standard invoice accounting**. For standard invoice VAT, choose a posting liability account or leave the selector at **Create VAT Control automatically**.
5. Save **UK company settings**.

The company number, UTR, VAT registration number, registered office, incorporation date, deadline fields, and notes are optional at database level. Missing company number, registered office, or incorporation date appears in the notes checklist; an absent VAT number is also flagged when the company is recorded as VAT registered. Deadline and filed-on dates are user-maintained facts—Njord does not calculate statutory deadlines or contact an authority to verify filing.

Saving is atomic. PostgreSQL creates or checks the five root accounts, adds the three ordinary onboarding accounts if absent, stores the profile and first period, and selects or creates the VAT control account when required. If any part is invalid, none of it is committed. An existing account which conflicts with the required hierarchy also causes the operation to fail rather than being silently reinterpreted.

A Book can have only one base jurisdiction profile. A UK profile also prevents the Book from being changed to an ineligible entity type or a non-GBP reporting currency while that profile remains active.

The current browser form manages one accounting period. The database supports further periods, but they presently require direct SQL. The packaged appliance exposes no end-user network SQL service, so advanced setup is currently an operator or development path rather than a finished browser workflow.

## Periods

An accounting period has a stable identifier, inclusive start and end dates, a status of **Open**, **Closed**, or **Filed**, optional accounts and Corporation Tax due dates, optional filed-on dates, and notes. Periods in one Book may not overlap. After initial setup, the period identifier shown in the Book form is read-only; its dates, status, and tracking fields remain editable.

Reports choose their default dates from the explicit periods rather than assuming a calendar year. The usual choice is the period containing today's date, then the latest past period, then the nearest future period. A statutory Profit & Loss, Statement of Changes in Equity, or Corporation Tax working paper warns unless its selected range exactly matches a configured period. A statutory Balance Sheet or Notes Checklist warns unless its date is a configured period end.

A set of company accounts can cover more than twelve months, but one Corporation Tax accounting period cannot. The current pack does not model the necessary split. Its Corporation Tax working paper therefore refuses a selected range longer than twelve months and tells the preparer to split it first.

## Three independent mappings

Account names and the five broad classes—Asset, Liability, Equity, Income, and Expense—do not determine legal presentation or tax treatment. Each active posting account needs the classifications relevant to its use.

| Mapping | Question answered | Examples shipped by the pack |
|---|---|---|
| Statutory | Where does this account appear in the accounts? | Turnover, tangible assets, administrative expenses, debtors |
| Corporation Tax | How does it affect the tax working paper? | Taxable income, allowable expense, disallowable expense, non-taxable, capital-allowance pool |
| VAT | How is this sale or purchase treated? | Standard, reduced, zero-rated, exempt, outside scope; blocked input VAT |

The mappings are deliberately independent. For example, **Client Entertainment** in the demonstration Book is:

- an administrative expense in the statutory Profit & Loss;
- a disallowable expense in the Corporation Tax working paper; and
- a purchase with blocked input VAT in the VAT working paper.

Those choices demonstrate the mechanism; they are not a rule for every meal or event. Classification still depends on the real facts and evidence.

PostgreSQL permits statutory mappings only to compatible, non-computed statement lines. It permits sale VAT mappings only on Income accounts and purchase VAT mappings only on Expense or Asset accounts. Mapped accounts must remain real posting accounts of the required class. Corporation Tax mappings can carry an inclusion fraction, allowing a supported account-level adjustment to be partial rather than all-or-nothing.

There is an important present limitation: the web interface has no editor for these three mapping tables. A new company Book can be structurally ready yet acquire mapping warnings as soon as transactions use its accounts. The demonstration company is fully mapped; a real custom chart currently requires direct SQL in `uk_account_statutory_mappings`, `uk_account_corporation_tax_mappings`, and `uk_account_vat_mappings`.

## Everyday accounting

The pack uses accrual accounting: recognise the sale or purchase when it belongs in the accounts, then record settlement separately. Using illustrative amounts, suppose the company issues an invoice for £1,000 plus £200 VAT.

| Invoice transaction | Debit | Credit |
|---|---:|---:|
| Trade Debtors | £1,200 | |
| Consultancy Revenue | | £1,000 |
| VAT Control | | £200 |

When the customer pays:

| Receipt transaction | Debit | Credit |
|---|---:|---:|
| Business Bank | £1,200 | |
| Trade Debtors | | £1,200 |

The receipt clears an asset; it does not create income a second time. Supplier invoices use the mirror image: debit the expense or asset and recoverable VAT, credit Trade Creditors, then clear the creditor when payment leaves the bank. See [Sales and Purchases Across Time](Sales-and-Purchases-Across-Time) for the full pattern.

For useful UK working papers, the routine is:

1. Enter complete, balanced transactions in the Journal or account register.
2. Keep revenue, expense, fixed-asset, tax, and control postings in distinct accounts where their treatment differs.
3. Attach supporting expense facts—vendor, invoice reference, purpose, receipt, net/VAT/gross split, and business-use fraction—when applicable.
4. For credit sales and purchases, link the receivable or payable posting to a trade party and invoice; link later clearing postings through payment allocations.
5. Reconcile bank and control accounts independently of tax classification.
6. Review statutory, Corporation Tax, and VAT mappings whenever a posting account is added or its use changes.

Expense evidence, trade-party records, invoices, allocations, and mapping tables currently have no browser editor. The register can record the authoritative monetary transactions, but these supporting facts require direct SQL. The aged schedules cannot infer individual invoices from a control-account balance, so they remain empty or incomplete without that metadata.

## VAT behaviour

The VAT working papers support the standard invoice scheme only. They select mapped Income, Expense, and fixed-asset postings by transaction date. A posting's mapped behaviour supplies its return boxes and recovery fraction. Explicit net and VAT evidence takes precedence where recorded; otherwise SQL derives VAT from the ledger net and mapped behaviour. Purchase recovery is also reduced by the recorded business-use fraction.

The nine-box working paper then compares its result with movement and closing balance in the explicit VAT control account. Signed postings preserve credit notes and reversals: a reversing sale reduces output VAT rather than increasing it.

This is a calculation and reconciliation surface, not a VAT-period ledger. Njord does not store obligation periods, settle tax-point differences, freeze submitted returns, transmit through Making Tax Digital, or retain HMRC acknowledgements. Every VAT report therefore reminds the user to verify its transaction-date boundary and control-account reconciliation. HMRC's current [VAT Return box guidance](https://www.gov.uk/guidance/how-to-fill-in-and-submit-your-vat-return-vat-notice-70012) explains the official return and states the software-submission requirement.

## Corporation Tax behaviour

The computation begins with profit before tax from the statutory P&L mapping. It then displays the effect of each Corporation Tax-mapped account:

- disallowable expenditure is added back according to its inclusion fraction;
- non-taxable income is removed;
- partially included allowable expenses or taxable income produce the corresponding adjustment;
- the accounts tax charge is excluded from profit before tax rather than adjusted twice;
- capital-allowance-pool movements are shown separately; and
- manual-adjustment classifications appear as unresolved review rows because no adjustment amount is stored.

The result is **Tax-adjusted profit before capital allowances and losses**. It is not taxable total profits and it is not a Corporation Tax liability. The report intentionally leaves capital allowances claimed and tax liability blank.

HMRC says that a Company Tax Return comprises the CT600, any supplementary pages, company accounts, and tax computations, normally with accounts and computations in iXBRL. See [Company Tax Return obligations](https://www.gov.uk/guidance/company-tax-return-obligations). Njord currently produces none of that filing artefact.

## Reports supplied

A complete UK setup receives the general **Balance Sheet**, **Net Worth**, **Trial Balance**, **Profit & Loss**, and **Cash Flow** reports plus these eleven pack reports:

| Group | Report | Date basis | What it actually shows |
|---|---|---|---|
| UK statutory accounts | UK Statutory Profit & Loss | Period | Mapped FRS 105-style headings and computed subtotals |
| UK statutory accounts | UK Statutory Balance Sheet | As at | Mapped assets, liabilities, equity, and computed subtotals |
| UK statutory accounts | Statement of Changes in Equity | Period | Opening equity, profit or loss, contributions, distributions, other movement, closing equity |
| UK statutory accounts | UK Statutory Notes Checklist | As at | Profile facts, matching period, mapping counts, and fixed-asset count—not narrative notes |
| HMRC | Corporation Tax Computation | Period | Accounting profit and mapping-based adjustments before allowances and losses |
| HMRC | VAT Return Working Paper | Period | Nine VAT boxes plus VAT-control movement, difference, and closing balance |
| Supporting schedules | VAT Detail | Period | Posting-level counterparty, reference, account, net, VAT, recovery, and behaviour |
| Supporting schedules | Fixed Asset Ledger Schedule | Period | Account-level opening book value, movement, closing book value, and latest estimate |
| Supporting schedules | Director Loan Schedule | Period | Opening balance, debits/advances, credits/repayments, and closing balance for accounts explicitly marked as director loans |
| Supporting schedules | Aged Debtors | As at | Outstanding customer invoices aged from due date |
| Supporting schedules | Aged Creditors | As at | Outstanding supplier invoices aged from due date |

The fixed-asset schedule is not a per-item asset register and does not calculate depreciation or capital allowances. A latest market estimate can accompany an account, but it never replaces posted book value. The aged schedules derive invoice amounts from linked receivable or payable postings, deduct only allocations whose payment date is on or before the report date, and divide what remains into current, 1–30, 31–60, 61–90, and 91-plus days overdue.

## Ready, warned, and blocked

**UK setup complete** has a narrow structural meaning. The Book has:

- a UK profile;
- the five compatible root accounts;
- at least one accounting period; and
- a posting GBP liability selected as VAT control when the recorded VAT scheme is not **Not registered**.

Only then does the Reports page offer the UK catalogue. Readiness does not prove micro-entity eligibility, completeness, correct mappings, reconciled balances, or filing status.

Report validation is more exacting. Expect visible messages for:

- a legal form other than private limited by shares or a framework other than FRS 105;
- active non-GBP accounts in the selected dates;
- a VAT scheme other than standard invoice accounting;
- a missing VAT control account;
- dates which do not match a configured period or period end;
- a Corporation Tax range longer than twelve months; and
- active accounts lacking statutory, Corporation Tax, or VAT mappings.

The statutory, Corporation Tax, and VAT calculations yield no rows when their legal form or framework is unsupported. Unsupported VAT schemes, missing VAT control, foreign-denominated activity, and overlong Corporation Tax ranges likewise suppress the affected calculations. Unmapped statutory activity is shown as a warning row and excluded from statutory totals. An incomplete statutory P&L mapping also makes accounting profit—and therefore the Corporation Tax subtotal—unavailable. Do not silence these messages by choosing a convenient mapping; establish the fact first.

## Period-end review

Before handing the working papers to an accountant or responsible director:

1. Reconcile bank, credit-card, loan, debtor, creditor, VAT, payroll, and tax-control accounts.
2. Search for uncategorised postings and accounts used for more than one tax treatment.
3. Check cut-off: unbilled work, late supplier invoices, accruals, prepayments, deferred income, and transactions dated into the wrong period.
4. Compare aged debtors and creditors with their ledger control accounts; investigate missing invoice metadata and unallocated payments.
5. Review fixed-asset additions, disposals, depreciation postings, director-loan movements, and dividends.
6. Resolve every report validation message and inspect every unmapped row.
7. Reperform the VAT-control reconciliation and verify the selected VAT dates against the actual obligation.
8. Review the Corporation Tax schedule for matters deliberately outside the model.
9. Have the accounts and tax treatment reviewed and approved by the appropriate people.

The official accounts process includes director approval and other contents which depend on the company's circumstances. Companies House describes the required components and filing process in its current [guidance on preparing and filing company accounts](https://www.gov.uk/government/publications/life-of-a-company-annual-requirements/life-of-a-company-part-1-accounts).

## What the pack does not produce

Every UK output is a live preparation report. Njord does **not** currently produce:

- a complete set of Companies Act accounts;
- comparatives, narrative disclosures, director approval or signature, audit-exemption statements, pagination, or an immutable approved snapshot;
- a valid iXBRL accounts document or taxonomy tagging;
- a CT600, supplementary pages, iXBRL tax computation, Corporation Tax rate calculation, or electronic submission;
- a VAT return submission through Making Tax Digital, an obligation record, receipt, amendment, or acknowledgement; or
- automatic treatment for losses, group relief, chargeable gains, R&D relief, marginal relief, associated companies, close-company loan charges, or capital-allowance claims.

The database exposes a small semantic UK-facts surface for future tagging. It is not an iXBRL document. A real filing layer would need to freeze an approved period, generate and validate the current authority artefacts, authenticate, submit, retain acknowledgements, and support amendments.

Use the pack for disciplined bookkeeping, explicit classification, and reviewable working papers. File using a current supported service or adviser. GOV.UK distinguishes the two destinations: annual accounts go to Companies House, while the Company Tax Return goes to HMRC; see [filing accounts and tax returns](https://www.gov.uk/prepare-file-annual-accounts-for-limited-company/file-your-accounts-and-company-tax-return).

Related chapters: [How Jurisdiction Packs Work](How-Jurisdiction-Packs-Work), [Accounting Profit and Taxable Profit](Accounting-Profit-and-Taxable-Profit), [Expenses, Evidence, and Long-Lived Assets](Expenses-Evidence-and-Long-Lived-Assets), and [Period-End Review](Period-End-Review).
