# Report Reference

The Reports page is a catalogue supplied by PostgreSQL. Every report owns either an **as-of** date or an inclusive **period**. Validation messages belong to the report result and should be read before its figures.

An entry in this matrix means that the report is implemented. It does not mean that Njord submits a return, certifies a treatment, or supplies all data automatically.

## Reports in every Book

| Report | SQL identifier | Date | Purpose |
|---|---|---|---|
| Balance Sheet | `balance-sheet` | As of | Posted Assets, Liabilities, and Equity, including cumulative current earnings |
| Net Worth | `net-worth` | As of | Current asset estimates less liabilities; also supplies the twelve-month bar chart |
| Trial Balance | `trial-balance` | As of | Debit and credit balances across posting accounts |
| Profit & Loss | `profit-loss` | Period | Income, Expenses, and net result for the selected interval |
| Cash Flow | `cash-flow` | Period | Cash-account movement grouped by the current SQL activity rule |

Use the [Balance Sheet](Balance-Sheet-and-Equity), [Profit and Loss Statement](Profit-and-Loss), [Trial Balance](Trial-Balance-Debits-and-Credits), [Cash Flow Statement](Cash-Flow), and [Asset Valuation and Net Worth](Commodities-Valuation-and-Net-Worth) chapters to interpret them.

## UK company pack

The following reports appear only for a ready UK company profile. Statutory, Corporation Tax, and VAT classifications are independent explicit account mappings.

| Group | Report | SQL identifier | Date | Principal dependency |
|---|---|---|---|---|
| UK statutory accounts | UK Statutory Profit & Loss | `uk-statutory-profit-loss` | Period | Statutory P&L mappings and exact accounts period |
| UK statutory accounts | UK Statutory Balance Sheet | `uk-statutory-balance-sheet` | As of | Statutory Balance Sheet mappings and period end |
| UK statutory accounts | Statement of Changes in Equity | `changes-in-equity` | Period | Equity postings and period |
| UK statutory accounts | UK Statutory Notes Checklist | `uk-statutory-notes` | As of | Profile, mappings, and preparation checks |
| HMRC | Corporation Tax Computation | `corporation-tax` | Period | Statutory and Corporation Tax mappings |
| HMRC | VAT Return Working Paper | `vat-return` | Period | Standard invoice VAT mappings and control account |
| Supporting schedules | VAT Detail | `vat-detail` | Period | Mapped posting-level VAT activity |
| Supporting schedules | Fixed Asset Ledger Schedule | `fixed-asset-schedule` | Period | Accounts marked `fixed_asset` |
| Supporting schedules | Director Loan Schedule | `director-loan-schedule` | Period | Accounts explicitly classified as director loans |
| Supporting schedules | Aged Debtors | `aged-debtors` | As of | Linked receivable invoices and allocations |
| Supporting schedules | Aged Creditors | `aged-creditors` | As of | Linked payable invoices and allocations |

These are preparation schedules, not Companies House accounts, iXBRL, CT600, VAT submissions, or acknowledgements. See the [United Kingdom Company Pack](UK-Company-Pack).

## Panama business pack

The six base reports require a Panama business profile and fiscal period. The four property reports additionally require the residential-property extension and at least one property.

| Scope | Report | SQL identifier | Date | Principal dependency |
|---|---|---|---|---|
| Business | Panama Corporate Income Tax Working Paper | `panama-income-tax` | Period | Income-tax mappings and configured policy |
| Business | Panama Form 20 Third-party Payments | `panama-form-20` | Period | Third parties and linked reportable payments |
| Business | Panama Form 43 Threshold Check | `panama-form-43-threshold` | Period | Book activity and effective configured thresholds |
| Business | Panama Dividend & Complementary Tax Schedule | `panama-dividend-tax` | Period | Recorded dividend distributions and tax amounts |
| Business | Panama Business Compliance Calendar | `panama-compliance-calendar` | Period | Recorded or derived review dates |
| Business | Panama ITBMS Working Paper | `panama-itbms` | Period | ITBMS mappings, policy, and control account |
| Residential property | Panama Residential Rent Roll | `panama-rent-roll` | As of | Properties, units, tenants, and leases |
| Residential property | Panama Property Profit & Loss | `panama-property-profit-loss` | Period | Property-account and repair/capital mappings |
| Residential property | Panama Property Tax Schedule | `panama-property-tax` | Period | Assessments, instalments, and linked payments |
| Residential property | Panama Repairs vs Capital Schedule | `panama-repair-capital` | Period | Posting-level property treatment mappings |

The labels “Form 20” and “Form 43” describe working datasets and checks. Nothing here is a filed DGI form. See the [Panama Business and Property Pack](Panama-Business-and-Property-Pack).

## Taiwan business and manufacturing pack

Taiwan report titles, headings, messages, and textual cells are supplied in Traditional Chinese. The parenthetical English descriptions below are explanatory, not alternative UI titles.

| Scope | Display title | SQL identifier | Date | Principal dependency |
|---|---|---|---|---|
| Business tax | 營業人銷售額與稅額申報書（401）工作底稿 *(401 working paper)* | `taiwan-business-tax-401` | Period | Ledger-linked uniform invoices and business-tax treatments |
| Business tax | 統一發票登記簿 *(Uniform Invoice Register)* | `taiwan-uniform-invoices` | Period | Ledger-linked uniform invoices |
| Annual preparation | 營利事業所得稅工作底稿 *(Profit-Seeking-Enterprise Income Tax working paper)* | `taiwan-income-tax` | Period | Explicit income-tax mappings |
| Annual preparation | 扣繳付款明細表 *(Withholding Payment Detail)* | `taiwan-withholding` | Period | Ledger-linked withholding evidence |
| Annual preparation | 營業及稅務覆核行事曆 *(Business and Tax Review Calendar)* | `taiwan-compliance-calendar` | Period | Recorded review dates and periods |
| Operations | 應收及應付帳款帳齡分析 *(AR/AP Ageing)* | `taiwan-trade-aging` | As of | Linked trade invoices and allocations |
| Manufacturing inventory | 存貨進銷存明細表 *(Inventory Rollforward)* | `taiwan-inventory-rollforward` | Period | Inventory items, movements, and ledger values |
| Manufacturing cost | 直接材料耗用分析 *(Direct Material Usage)* | `taiwan-direct-material-usage` | Period | BOM standards and production issues |
| Manufacturing cost | 生產成本及單位成本表 *(Production and Unit Cost)* | `taiwan-production-cost` | Period | Run-linked material, labour, overhead, and completion postings |
| Manufacturing production | 射出成型生產及良率日報 *(Production and Yield)* | `taiwan-production-yield` | Period | Production runs, quantities, machine, and mould |
| Manufacturing management | 產品毛利分析 *(Product Margin)* | `taiwan-product-margin` | Period | Product sales, inventory cost, and quantity evidence |
| Manufacturing assets | 機器設備及模具明細表 *(Machine, Equipment, and Mould Register)* | `taiwan-equipment-register` | As of | Equipment records and linked asset/depreciation accounts |

Manufacturing reports require the optional manufacturing profile. They do not infer production records from ordinary expense descriptions. See the [Taiwan Business and Manufacturing Pack](Taiwan-Business-and-Manufacturing-Pack).

## Presentation contract

Report titles, groups, parameter kinds, columns, alignments, value formats, tree columns, rows, validation messages, and chart series originate in SQL. Elm has a generic table renderer and a generic single-series bar-chart renderer. Consequently, adding a conforming tabular report or bar chart does not require report-specific Elm business logic.

That uniform renderer does not make every report comparable. “As of” and “period” answer different questions, working papers depend on explicit pack mappings, and Net Worth may use market estimates which the Balance Sheet deliberately ignores. Always read the report's own description and messages.
