# Accounting Profit and Taxable Profit

Accounting profit describes business performance under an accounting policy. Taxable profit is a jurisdiction-specific amount used as part of a tax computation. They often begin with many of the same transactions, but they are not interchangeable.

Njord preserves this distinction structurally. The ledger records the accounts. Separate, explicit mappings classify ledger accounts for statutory presentation, income tax, and indirect tax. Changing a tax classification therefore does not rewrite the transaction or falsify the Profit & Loss.

## Accounting starting point

For a period, the ordinary Profit & Loss combines income and expense postings recognised in that period. Under accrual accounting, those postings need not coincide with cash receipts and payments. Depreciation, accruals, prepayments, receivables, and payables can all affect accounting profit without a same-day bank movement.

The result is *profit before tax* only in the accounting sense. A tax working paper may then apply adjustments such as:

- excluding non-taxable income;
- adding back expenses which were valid accounting costs but are not deductible;
- applying a partial inclusion fraction;
- separating capital expenditure from revenue deductions;
- recording capital-allowance or depreciation differences; and
- flagging adjustments which require manual calculation.

Tax law may also introduce rates, thresholds, losses, elections, reliefs, group rules, source rules, and timing rules which do not appear in the general ledger at all.

## Disallowable expenses

Suppose a UK company spends £120 entertaining a client. The company incurred the cost, so the transaction belongs in its accounts and reduces accounting profit. If the relevant Corporation Tax treatment is disallowable, the tax working paper adds the mapped amount back when moving towards an indicative taxable result.

Do not delete the expense, assign it automatically to a director, or post it to equity to alter the tax subtotal. Each treatment asserts a different economic fact.

Likewise, “disallowable” does not by itself mean that the employee or director has taxable personal income. Company deductibility, employment benefits, reimbursement rules, and indirect-tax recovery are separate questions.

If one restaurant bill contains employee subsistence and client hospitality, split it between suitable posting accounts and map them independently. Separate postings and mappings provide an auditable classification; descriptions do not.

## Independent classifications

One account may need several classifications because each report asks a different question.

| Classification | Question answered |
|---|---|
| Chart hierarchy and account class | Where does the account sit in the internal books? |
| Statutory mapping | Under which financial-statement heading should it appear? |
| Income-tax mapping | How should its amount affect the tax working paper? |
| Indirect-tax mapping | Does it represent a sale or purchase, at what treatment and recovery fraction? |
| Operational metadata | Which property, product, director, invoice, or asset explains it? |

Account names are editable and translatable, so they never determine tax treatment. Country packs require stable explicit mappings.

Mappings also have type constraints. A UK VAT sale mapping, for example, requires an Income account; a purchase mapping requires an Expense or Asset account. Computed statutory headings cannot receive account mappings. These checks prevent internally contradictory configuration while leaving substantive tax judgement to the preparer.

## Inclusion fractions and clean splits

The UK, Panama, and Taiwan income-tax mappings can carry an inclusion fraction. This is useful where an account has a stable, defensible proportion—for example, a consistently applied business-use allocation.

An inclusion fraction cannot replace account design. Separate transactions with different legal character into distinct accounts or postings; otherwise a permanent fraction obscures what was excluded and why.

The generic business-expense `business_use_percent` is factual metadata. A country pack's mapping determines how ledger activity enters that pack's working paper. The software deliberately does not equate the two.

## Indirect and income tax

VAT, Panama ITBMS, and Taiwan business tax generally track tax on transactions rather than profit. The bookkeeping pattern therefore uses control accounts:

- tax charged to customers is normally a liability to the tax authority, not sales income;
- recoverable tax on purchases is normally separated from the expense or asset cost; and
- payment to or repayment from the authority clears the control balance.

A country working paper maps relevant sales and purchase accounts to explicit treatments and compares derived activity with the control account where the pack supports that check. Recovery can be full, partial, blocked, exempt, zero-rated, or outside scope depending on the configured treatment.

The following pairs are distinct:

| Accounting or tax concept | Different concept |
|---|---|
| Zero-rated sale | Exempt sale |
| No tax shown | Outside the scope |
| Business purpose | Deductible for income tax |
| Tax charged on a receipt | Recoverable input tax |
| Depreciation in the accounts | Capital allowance or tax depreciation |
| Balanced tax-control account | Correct and filed return |

The ledger and evidence provide the audit trail. The mapping says how a working paper should group it. Neither proves that the selected legal treatment applies.

## Current pack calculations

### United Kingdom

The Corporation Tax working paper starts from accounting profit before tax using statutory P&L mappings, then applies explicit Corporation Tax mappings such as taxable income, allowable expense, disallowable expense, non-taxable amount, capital-allowance pool, or manual adjustment. Unmapped active accounts are called out.

It is not a complete Corporation Tax engine. It does not currently implement, among other matters, effective-dated rates, marginal relief, losses, group relief, chargeable gains, R&D relief, close-company loan charges, CT600 XML, or submission.

The VAT working paper covers the standard invoice scheme only. It uses explicit sale/purchase behaviours, rates, return boxes, recovery fractions, and a configured VAT control account. Cash accounting, flat-rate treatment, obligation periods, tax-point adjustments, MTD submission, and HMRC acknowledgements are not implemented.

### Panama

The income-tax working paper reconciles mapped accounting income and expenses to an indicative taxable result. Unmapped income and expense appear as review rows and are excluded from the tax subtotal. Effective-dated policy rows and configured thresholds support review, but they do not establish filing applicability.

The ITBMS working paper groups mapped taxable, exempt, and out-of-scope activity and provides a control check. It is not Form 430. Form 20, Form 43, dividend, and calendar reports are likewise preparation schedules, not filed returns or legal conclusions.

### Taiwan

The profit-seeking-enterprise income-tax working paper applies explicit account treatments and leaves unmapped income or expense outside the subtotal with a Traditional Chinese warning. It stops before a final tax calculation.

The 401-labelled business-tax report summarizes ledger-linked uniform invoices using their explicit sale/purchase treatments and recoverable fractions. It is a working paper, not an official Form 401. Withholding evidence and the review calendar are also ledger-backed preparation records rather than submissions.

## Missing mappings

Njord neither guesses from an account name or class nor assigns a silent default. Pack validation emits messages. Working papers show warning rows or explicitly exclude the amount from the affected subtotal. This preserves the distinction between a computed subtotal and an unsupported assumption.

Before relying on a working paper:

1. Reconcile the ordinary ledger and inspect the Trial Balance.
2. Confirm the accounting period and cut-off.
3. Review every active account without a required mapping.
4. Inspect large, unusual, related-party, capital, and mixed-purpose items.
5. Reconcile indirect-tax activity to its control account.
6. Review the pack's validation messages and documented unsupported cases.
7. Have the resulting treatment and filing obligations confirmed by a competent person for the jurisdiction.

## Working-paper boundary

A *working paper* explains how recorded facts were grouped and transformed for review. It can be repeatable, internally checked, and well supported without being a tax return.

A filing system needs more: approved and frozen periods, complete legal disclosures, current taxonomy or form rules, validation against authority specifications, credentials, submission transport, acknowledgements, amendments, and retention of the exact artefact filed. Njord does not currently provide that layer.

A visible report without validation messages satisfies only its implemented prerequisites. It does not establish complete obligations, correct judgement, approval, or filing.

Continue with the [Jurisdiction Pack Model](How-Jurisdiction-Packs-Work).
