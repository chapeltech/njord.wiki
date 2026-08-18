# Panama Business and Property Pack

The Panama pack adds ledger-backed preparation schedules for a Panamanian business. Its base profile is deliberately small; an optional extension adds the operational records useful to a residential landlord.

It is still an accounting package. Njord does not decide that a transaction is Panamanian-source, that a lease qualifies for an exemption, that a return is required, or that a configured rate remains current. It does not create or submit DGI, municipal, Panamá Emprende, or MIVIOT forms. The reports are working papers to review with the responsible Panamanian accountant or adviser.

## Enabling the base business pack

The Book page offers Panama settings only when:

- the Book has an entity type that permits business packs;
- its current reporting currency is PAB or USD; and
- it does not already have another jurisdiction profile.

The form records the legal name, RUC and optional verification digit, legal form, municipality, incorporation date, resident agent, registered address, operations-notice number, ITBMS-registration flag, lodging-activity flag, notes, and one named fiscal period. Legal forms currently include corporation, limited-liability company, foreign branch, sole proprietor, and a manual-review choice.

Saving the form creates any missing standard Asset, Liability, Equity, Income, and Expense roots. It does **not** create a Panama chart of accounts, tax mappings, control accounts, properties, or transactions. Those remain deliberate Book data.

The saved fiscal period has start and end dates, a status, optional income-tax and municipal due dates, and notes. SQL supports multiple non-overlapping periods, although the current Book form creates or updates one named period. Statuses—Open, Prepared, Filed, and Closed—record workflow only; Closed does not lock the ledger.

Each period is pinned to an effective-dated tax-policy row. Njord currently ships a policy labelled **Current Panama working-paper assumptions (review annually)**, effective from 2026. Its rates and thresholds are editable reference assumptions, not timeless law. Adding a new policy does not move an existing period to it; editing the policy already referenced by a period does change that period’s live reports. Treat policy maintenance as a controlled accounting change, not as automatic legal updating.

## What is editable in the browser today

The Book page can maintain the profile fields above, its displayed period, and the residential-property switch. Reports are rendered in the browser from SQL definitions.

The detailed setup is currently a direct-SQL surface: account mappings, control accounts, extra periods, tax instalments, third-party tags, dividend facts, properties, units, tenants, leases, assessments, and property-cost mappings do not yet have dedicated Web UI editors. This is shipped and constrained database functionality, but it should not be confused with a finished browser workflow. The appliance exposes no end-user network SQL service; this path is presently for a trusted operator or development environment.

An empty residential-property extension can be disabled from the Book page. Once dependent property or tenant records exist, disabling is refused rather than cascading away evidence; remove that data explicitly first.

## Classifying the ledger

The ledger remains authoritative for money. Panama tables attach stable classifications and preparation facts without rewriting postings or guessing from account names.

### Income tax

Each mapped account receives one income-tax treatment and an inclusion percentage:

| Treatment | Current working-paper effect |
|---|---|
| Panama-source taxable income | Adds the included amount |
| Deductible business expense | Subtracts the included amount |
| Foreign-source exempt income | Shows the accounting amount; taxable effect is zero |
| Non-deductible expense | Shows the accounting amount; taxable effect is zero |
| Excluded | Shows the accounting amount; taxable effect is zero |
| Capital/depreciation item | Requires review; no automatic taxable effect |
| Manual adjustment | Requires review; no automatic taxable effect |

Income treatments that require Income accounts and expense treatments that require Expense accounts are enforced in PostgreSQL. Placeholder groups cannot be mapped. Changing a mapped account later to an incompatible class is also rejected.

Unmapped Income and Expense activity appears as warning rows in the income-tax working paper and is excluded from its subtotal. The result is explicitly before losses, incentives, credits, source analysis, claims, and manual adjustments.

The report is currently titled **Panama Corporate Income Tax Working Paper** and applies the configured corporate policy rate even though the base profile also permits a sole proprietor. That indicative calculation is therefore not appropriate to every legal form; the title is not an eligibility decision.

### ITBMS

ITBMS mappings are independent of income-tax mappings. A sale mapping must point to an Income account; a purchase mapping must point to an Expense or Asset account. Current treatments distinguish standard, lodging, zero-rated, exempt, and out-of-scope sales, and recoverable, non-recoverable, exempt, and out-of-scope purchases.

The working paper applies the rate in the period’s pinned policy and the treatment’s recovery percentage. It then compares mapped net tax with movement through optional ITBMS payable and receivable control accounts. Those controls must be non-placeholder accounts in the Book’s reporting currency: payable is a Liability and receivable is an Asset.

Unmapped Income or Expense postings are excluded and produce a page warning. The profile’s **ITBMS registered** and **lodging activity** checkboxes record facts; they neither decide whether registration is legally required nor override account treatments. The result is not Form 430. The [DGI Form 430 page](https://dgi.mef.gob.pa/DInforme/Formulario430) remains the authoritative filing context.

### Third parties, payments, and dividends

A Panama third party extends a generic customer or supplier with taxpayer identity, verification digit, party type, country, and a Form 20 reportable flag. A reportable-payment tag links that party and a payment category to the actual outgoing Asset or Liability posting. If the posting is later changed so that it is no longer a valid outgoing payment, PostgreSQL rejects the change rather than retaining false evidence.

The Form 20 schedule aggregates tagged postings by party and category. Missing taxpayer identity is flagged. The shipped payment-category rows do not contain Form 20 codes, so they deliberately produce **Form code not configured — review** until suitable codes are maintained. Applicability is not inferred; compare the result with the [DGI Form 20 guidance](https://dgi.mef.gob.pa/DInforme/Formulario20).

Dividend distributions are separate preparation facts: declaration and payment dates, recipient, source, gross distribution, recorded dividend and complementary tax, tax-payment date, and an optional ledger transaction. Njord validates that recorded taxes are non-negative and do not exceed the gross distribution, but it does not derive them. A tax amount without a payment date is warned. The schedule is not Form 07; consult the [DGI Form 07 guidance](https://dgi.mef.gob.pa/DInforme/Formulario07).

Estimated income-tax instalments are likewise explicit schedules of due, paid, and amount facts, not amounts generated from a hidden formula.

## The ten reports

All reports use the generic SQL-defined renderer. Six belong to the base business profile:

| Report | Current result |
|---|---|
| Panama Corporate Income Tax Working Paper | Mapped accounting amounts, taxable effects, mapped profit, indicative taxable subtotal, and indicative policy-rate tax |
| Panama Form 20 Third-party Payments | Tagged outgoing payments grouped by party and nature, with identity/code warnings |
| Panama Form 43 Threshold Check | Gross ledger Income and closing Asset balances compared with configured policy thresholds or an explicit profile override |
| Panama Dividend & Complementary Tax Schedule | Recorded distributions and tax-payment status by recipient and source |
| Panama Business Compliance Calendar | Configured return dates, Form 43 coverage, and explicit estimated-tax instalments; overdue incomplete dates are warnings |
| Panama ITBMS Working Paper | Mapped output and recoverable input tax, net mapped ITBMS, control movement, and difference |

The Form 43 report is only a threshold indicator. It does not produce the purchase/import detail required by the actual report; use the [DGI Form 43 guidance](https://dgi.mef.gob.pa/DInforme/Formulario43) to determine applicability and filing content. The Compliance Calendar does not discover obligations: it displays configured facts and should be checked against the current [DGI tax calendar](https://dgi.mef.gob.pa/Calendario/Calendario).

Four more reports appear only after the property extension is enabled and at least one property exists:

| Report | Current result |
|---|---|
| Panama Residential Rent Roll | Leases active on an as-of date, with property, unit, tenant, term, rent, treatment, deposit, registration, and consignment status |
| Panama Property Profit & Loss | Rent and mapped repairs, other costs, capital additions, and net before tax by property |
| Panama Property Tax Schedule | Recorded assessment and instalment facts whose due dates fall in the selected period |
| Panama Repairs vs Capital Schedule | Posting-level descriptions, amounts, and treatment; manual-review mappings are warnings |

The reports translate ledger activity through Njord’s shared dated valuation rules. An absent conversion rate can leave an amount or subtotal unavailable rather than being treated as zero.

## Modelling residential property

The extension records properties, units, tenants, and leases without turning them into ledger substitutes. A sensible chart keeps the distinct economic balances visible:

```text
Assets
  Rental Property
    Marina Vista — Land
    Marina Vista — Building
    Marina Vista — Improvements
    Marina Vista — Accumulated Depreciation

Liabilities
  Mortgage Payable
  Tenant Deposits Held

Income
  Marina Vista — Rent

Expenses
  Marina Vista — Repairs
  Marina Vista — Depreciation
  Marina Vista — Property Tax
```

Land, building, and optional improvements must be distinct non-placeholder fixed-asset accounts. The optional accumulated-depreciation account is a separate Asset-class contra balance, and rent points to an Income account. A mortgage is deliberately a separate Liability account; the current property register has no mortgage field or automatic property-to-loan link.

For a PAB 700,000 acquisition financed by PAB 200,000 capital and a PAB 500,000 mortgage, allocate the cost between the Land and Building postings and put the debt in Mortgage Payable. Do not post one net “property after mortgage” asset. Subsequent market estimates for the fixed-asset accounts belong in `account_valuations`; they affect [Net Worth](Commodities-Valuation-and-Net-Worth), not book cost or profit.

Property P&L attribution is account-based. Give each property distinct rent and cost accounts: one cost account can map to only one property, while reusing a rent account across properties would repeat the same account activity in each property’s report.

## Units, tenants, leases, and deposits

A property can contain named units with optional bedroom and floor-area facts. A tenant can optionally link to the generic trade-party record used by invoices. A lease joins one tenant to one unit and records dates, monthly rent, explicit ITBMS treatment, exclusive-residential-use status, security deposit, contract-registration date, and deposit-consignment date.

The shipped treatment **Exclusive residential lease over six months (exempt)** can be selected only with exclusive residential use; a fixed end date must be more than six months after the start. An open-ended lease passes the structural duration check. These constraints catch contradictory data, not legal uncertainty. They mirror the broad rule described by the [DGI’s current exempt-services guidance](https://dgi.mef.gob.pa/itbms/SE-Itbms), but the user must establish that a particular contract qualifies.

The rent roll includes only leases active on its as-of date. It warns when contract registration has not been recorded, or when a non-zero deposit lacks a consignment date. The optional tenant-deposit control must be a reporting-currency Liability account, but the current report does not reconcile the lease’s deposit figure to that account.

Registration and consignment are external acts. Njord merely records their dates. MIVIOT’s [Dirección General de Arrendamientos](https://www.miviot.gob.pa/direccion-de-arrendamiento/) publishes the current process and forms.

## Repairs, improvements, and property tax

The accounting question is whether expenditure maintains the property or creates or materially improves a longer-lived asset. Consider two payments:

- PAB 1,250 to restore a failed pipe is posted to an Expense account mapped as **Repairs and maintenance**; and
- PAB 12,840 for a kitchen modernization is posted to the Improvements Asset account mapped as **Capital improvements**.

The Repairs vs Capital Schedule exposes both classifications at posting level. The Property P&L deducts mapped repairs and other operating costs, shows capital additions separately, and does not deduct those additions in its net-before-tax line. Depreciation is a separately posted Expense and can have its own mapping. Njord does not decide the boundary from the supplier description; DGI’s [income-tax guidance for rentals](https://dgi.mef.gob.pa/DInforme/GD-ISR) is external context, not executable policy.

Property-tax assessments store the supplied tax year, taxable value, annual assessment, optional early-payment discount, payment-in-full date, and reference. Instalments store explicit due and paid facts. The schedule lists instalments due in the selected period and warns when a configured due date is past and unpaid. It neither calculates an assessment from cadastral value nor applies the stored discount. Check the current position with the [DGI property-tax service](https://dgi.mef.gob.pa/INM/INM).

## Readiness and useful failures

Report availability is database-owned:

- base reports require a Panama business profile and at least one fiscal period;
- property reports additionally require the extension and at least one property; and
- reports needing policy data warn when no configured fiscal period covers the selected dates.

The Book page names incomplete setup directly: save the Panama profile, add a fiscal period, enable the optional extension, or add a property. Report pages also explain that unmapped Income/Expense postings are excluded or shown for review as appropriate.

Other errors protect meaning rather than merely satisfying form fields. Overlapping periods, incompatible account classes, placeholder mappings, a sale treatment attached as a purchase, an invalid control account, an exempt lease inconsistent with its recorded use or term, and an incoming posting tagged as a payment are all rejected in SQL. Existing evidence also prevents later account edits from invalidating those relations.

These checks prove internal consistency only. The operations-notice field can be checked against the official [Panamá Emprende public register](https://panamaemprende.gob.pa/buscar-consulta-new), but Njord neither obtains nor renews the notice. In the same way, the authoritative [DGI corporate return guidance](https://dgi.mef.gob.pa/DInforme/DJRP-Publico), filing systems, municipal requirements, and MIVIOT procedures remain outside the appliance. Review them at the time of preparation: official rules, forms, rates, and deadlines can change after the SQL policy was shipped.
