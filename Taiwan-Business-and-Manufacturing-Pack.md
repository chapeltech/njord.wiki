# Taiwan Business and Manufacturing Pack

Njord's Taiwan pack has two layers. The base layer supplies bookkeeping and preparation schedules for a Taiwan business. An optional injection-moulding extension adds stock, production-cost, machine, and mould records. The ledger remains the authority for money in both layers; the pack adds classifications, evidence links, periods, and operational quantities.

This chapter is in English, but the shipped Taiwan report titles, descriptions, groups, headings, validation messages, and textual cells are in Traditional Chinese (`zh-TW`). That remains true when the surrounding interface is displayed in English. Stable SQL identifiers stay language-neutral.

The pack produces **working papers, not filings**. It does not register a business, issue or transmit a uniform invoice, submit Form 401, calculate a final income-tax liability, create an electronic cost-schedule file, or decide which obligations apply.

## Enabling the base business pack

Start with a Book whose reporting currency is TWD and whose owner/entity type is a business type, such as company, sole trader, or partnership. A household Book does not offer jurisdiction settings merely because its currency is TWD.

On the **Book** page, the Taiwan settings collect:

- legal name, eight-digit Unified Business Number (UBN), legal form, establishment date, responsible person, and registered address;
- business-tax frequency, whether the business uses uniform invoices, and tax-registration notes;
- one explicit fiscal-period identifier, start and end dates, and status; and
- optional recorded dates for annual income tax, provisional income tax, and undistributed-earnings review.

The period dates and deadlines are facts entered by the user; Njord does not derive them from legislation. The demo's UBN, dates, registrations, and people are fictional.

One save atomically creates or repairs the five TWD root accounts, stores the profile and fiscal period, and optionally creates the manufacturing marker. It does **not** invent the chart below those roots, business-tax periods, control accounts, tax mappings, invoices, inventory, BOMs, or filing figures. Those detailed records currently have no dedicated browser editor and require direct SQL; because the appliance exposes no end-user network SQL service, that is presently an operator or development path.

The base pack is ready when all of the following are true:

1. a Taiwan business profile exists;
2. the five standard `Assets`, `Liabilities`, `Equity`, `Income`, and `Expenses` roots are TWD-denominated placeholders of the correct class; and
3. at least one fiscal period exists.

Until then, its report cards are withheld and the Book page identifies the missing profile or period. Setup also rejects a non-TWD Book, a blank legal name, a UBN not consisting of eight digits, an unknown legal form or tax frequency, invalid period dates or status, and overlapping fiscal periods.

## Explicit tax evidence

Tax meaning is never inferred from an account's name.

**Income-tax mappings** assign each relevant account a treatment and an inclusion fraction. Available effects include taxable or exempt income, deductible or non-deductible expense, capital/depreciation review, manual adjustment, and exclusion. Treatments that require Income or Expense accounts enforce that class. The working paper applies only the explicit mapping; an unmapped income or expense posting is omitted from its subtotal and produces a warning.

**Business-tax mappings** separately classify an account as a sale or purchase and attach a treatment such as standard, zero-rated, exempt, out of scope, creditable, or non-creditable. A sale mapping requires an Income account. A purchase mapping requires an Asset or Expense account. Direction and treatment must agree. Rates and recoverability live on editable SQL reference rows: they are reviewable configuration, not timeless facts embedded in Elm.

A **uniform-invoice evidence row** links an invoice number, direction, party, treatment, and optional product/export reference to an existing ledger transaction. It does not copy the monetary truth. The linked sale must have a credit to an Income account and any output-tax posting must be a credit to a Liability. A purchase must have a debit to an Asset or Expense and any input-tax posting must be a debit to an Asset. The invoice and ledger dates must agree, its treatment must have the same direction, and a mapped net account cannot contradict that treatment.

A **withholding-payment row** similarly links recipient, residency-review state, income category, and certificate reference to the existing payment. The gross posting must debit an Expense; an optional withheld amount must credit a Liability; and the recorded payment date must equal the ledger date. The report derives gross, withheld, and net amounts from those postings.

**Trade ageing** uses Njord's shared parties, trade invoices, control-account postings, and payment allocations. The invoice posting remains the authoritative receivable or payable. Allocations explain how later payments settle it; the as-of report ignores payments after the selected date.

## The six business reports

| Report | SQL report ID | What it shows |
|---|---|---|
| **營業人銷售額與稅額申報書（401）工作底稿** | `taiwan-business-tax-401` | Uniform invoices grouped by explicit treatment, with sales, purchases, output tax, recoverable input tax, and an indicative difference for review. It is not Form 401. |
| **統一發票登記簿** | `taiwan-uniform-invoices` | Date, invoice number, sale/purchase direction, party, treatment, net, tax, and gross amounts linked to the ledger. |
| **營利事業所得稅工作底稿** | `taiwan-income-tax` | Mapped book income and expense, inclusion treatment, and an indicative taxable effect. It deliberately stops before final tax. |
| **扣繳付款明細表** | `taiwan-withholding` | Recipient, category, gross payment, tax withheld, net payment, and certificate or residency-review state. |
| **營業及稅務覆核行事曆** | `taiwan-compliance-calendar` | User-recorded business-tax periods and fiscal review dates with their recorded completion and status. |
| **應收及應付帳款帳齡分析** | `taiwan-trade-aging` | Open customer and supplier invoices as of a date, including original, allocated, outstanding, due date, and overdue age. |

## Enabling manufacturing

Selecting **Injection-moulding manufacturing** on the Book page creates the optional profile. It makes the six manufacturing reports eligible, but the Book readiness check remains incomplete until at least one inventory item exists. Opening a manufacturing report without any items returns an explicit warning rather than an invented empty factory.

The extension records operational facts around the ledger:

- inventory items classified as raw material, consumable/packaging, work in progress, finished good, or recoverable scrap;
- positive movement quantities whose kind supplies direction: purchase, production issue or receipt, sale, return, adjustment, or scrap movement;
- BOM records with explicit effective-from/to dates, output quantity, material quantities, and expected scrap fractions; each run references the chosen revision;
- production runs with product, optional matching BOM, timestamps, planned/good/reject quantities, status, machine, and mould;
- equipment records for injection machines, moulds, robots, dryers, chillers, and other plant; and
- links from a production run to material-issue, labour-allocation, overhead-allocation, completion, and scrap transactions.

Each inventory item has one non-placeholder Asset account, and an inventory account can represent only one item. A movement's date must equal its linked transaction date. Its inventory posting must have the sign implied by the movement kind: a receipt increases the Asset; an issue or sale decreases it. Quantity is stored in the movement, while financial value comes from the posting.

A BOM's product must be a finished good; its lines may use only raw materials or consumables. A run's BOM must belong to its product. An assigned machine cannot be a mould, and an assigned mould must have the mould equipment kind. A completed run requires a completion timestamp.

Equipment cost is tied to a posting fixed-asset account. Optional accumulated-depreciation and depreciation-expense accounts must be posting Fixed Asset and Expense accounts respectively. Manufacturing cost mappings are equally explicit: direct material, WIP, and finished goods require Asset accounts; direct labour, overhead, and cost of goods sold require Expense accounts.

## One production flow

The demonstration factory `福爾摩沙精密塑膠有限公司` shows the intended division between quantities and money:

| Stage | Ledger event | Operational evidence |
|---|---|---|
| Buy resin | Debit raw-material inventory and input tax; credit bank or trade payables. | A purchase movement records kilograms received. |
| Issue material | Debit WIP; credit the relevant material inventories. | Production-issue movements link quantities to the run. |
| Incur and allocate labour | Record payroll/withholding, then debit WIP and credit the labour-clearing Expense. | The allocation transaction is linked to the run as `labour_allocation`. |
| Allocate overhead | Debit WIP and credit the overhead-clearing Expense. | The transaction is linked as `overhead_allocation`. |
| Complete the run | Debit finished-goods inventory and credit WIP. | A production receipt records good units; the transaction is linked as `completion`. |
| Sell goods | Debit receivable, credit sales/output tax, debit cost of sales, and credit finished goods. | The sale invoice names the product; a sale movement records units dispatched. |

The production-cost report therefore does not calculate money from a BOM. It totals linked postings according to the cost mappings. The BOM supplies an expected quantity benchmark; actual material cost and completed value remain ledger facts.

## The six manufacturing reports

| Report | SQL report ID | What it shows |
|---|---|---|
| **存貨進銷存明細表** | `taiwan-inventory-rollforward` | Opening quantity, receipts, issues, closing quantity, and the closing ledger value for every inventory item. |
| **直接材料耗用分析** | `taiwan-direct-material-usage` | BOM quantity expected for good output, actual production issues, quantity variance, and actual posted material cost. |
| **生產成本及單位成本表** | `taiwan-production-cost` | Linked material, labour, overhead, completed cost, good units, and completed cost per good unit by run. |
| **射出成型生產及良率日報** | `taiwan-production-yield` | Product, machine, mould, plan, good and rejected units, and yield by production run. |
| **產品毛利分析** | `taiwan-product-margin` | Product-linked invoice revenue, dispatched units, posted inventory cost, gross margin, and margin percentage. |
| **機器設備及模具明細表** | `taiwan-equipment-register` | Machine, mould, and auxiliary-equipment cost, accumulated depreciation, net book value, useful life, and location as of a date. |

## Warnings and fail-closed behaviour

Report validation warns when the selected dates are not covered by a configured fiscal period. The income-tax report warns about unmapped Income or Expense activity. If that report lacks a required currency conversion rate, the affected row is marked and the indicative total is withheld rather than silently understating the result.

Database constraints also prevent evidence from drifting away from its ledger transaction. Changing a transaction date, posting sign, account class, invoice treatment, movement kind, item kind, BOM product, or equipment role is rejected if dependent Taiwan records would become false. Correct the evidence and accounting facts together.

Manufacturing can be disabled only while no dependent inventory, equipment, BOM, production, or mapping records exist. Njord reports an error instead of cascading away production evidence.

## Official context and review boundary

Taiwan's Ministry of Finance describes manufacturer records including journals, general ledgers, raw-material or material ledgers, WIP and finished-goods ledgers, and production reports. The Ministry of Economic Affairs' Business Entity Accounting Act also addresses source documents, double entry, journals and ledgers, cost records, inventory measurement, and electronic accounting. Njord's schema is shaped to retain those concepts, but satisfying a data shape is not the same as satisfying every legal requirement. See the official [MOF guidance on books for manufacturers](https://www.etax.nat.gov.tw/etwmain/tax-info/understanding/tax-q-and-a/national/profit-seeking-enterprise-income-tax/imputation-credit-account/PpnrP3M) and the [MOEA Business Entity Accounting Act](https://law.moea.gov.tw/EngLawContent.aspx?id=10263&lan=E&media=print).

Business-tax periods and due dates should be checked against the business's actual registrations and current official guidance; the [MOF business-tax filing page](https://www.etax.nat.gov.tw/etwmain/tax-info/understanding/tax-q-and-a/national/business-tax/collection-prcedure/oVL9pwM) is a primary starting point. Have a Taiwan-qualified accountant or tax agent review the Book, mappings, evidence, and resulting working papers before using them to prepare any submission.
