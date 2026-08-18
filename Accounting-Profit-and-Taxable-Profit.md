# Accounting Profit and Taxable Profit

Accounting profit describes business performance under an accounting policy. Taxable profit is a jurisdiction-specific amount used as part of a tax computation. They often begin with many of the same transactions, but they are not interchangeable.

Njord preserves this distinction structurally. The ledger records the accounts. Separate, explicit mappings classify ledger accounts for statutory presentation, income tax, and indirect tax. Changing a tax classification therefore does not rewrite the transaction or falsify the Profit & Loss.

## The accounting starting point

For a period, the ordinary Profit & Loss combines income and expense postings recognised in that period. Under accrual accounting, those postings need not coincide with cash receipts and payments. Depreciation, accruals, prepayments, receivables, and payables can all affect accounting profit without a same-day bank movement.

The result is *profit before tax* only in the accounting sense. A tax working paper may then apply adjustments such as:

- excluding non-taxable income;
- adding back expenses which were valid accounting costs but are not deductible;
- applying a partial inclusion fraction;
- separating capital expenditure from revenue deductions;
- recording capital-allowance or depreciation differences; and
- flagging adjustments which require manual calculation.

Tax law may also introduce rates, thresholds, losses, elections, reliefs, group rules, source rules, and timing rules which do not appear in the general ledger at all.

## A disallowable expense remains an expense

Suppose a UK company spends £120 entertaining a client. The company incurred the cost, so the transaction belongs in its accounts and reduces accounting profit. If the relevant Corporation Tax treatment is disallowable, the tax working paper adds the mapped amount back when moving towards an indicative taxable result.

It would be wrong to delete the expense, charge it automatically to the director, or post it directly against equity merely to make the tax subtotal convenient. Those would assert different economic facts.

Likewise, “disallowable” does not by itself mean that the employee or director has taxable personal income. Company deductibility, employment benefits, reimbursement rules, and indirect-tax recovery are separate questions.

If one restaurant bill contains employee subsistence and client hospitality, split the transaction between suitably named posting accounts. Map the subsistence and entertainment accounts independently. That yields an auditable rule; a description-parsing algorithm or one blended “Meals” account does not.

## Independent classifications

One account may need several classifications because each report asks a different question.

| Classification | Question answered |
|---|---|
| Chart hierarchy and account class | Where does the account sit in the internal books? |
| Statutory mapping | Under which financial-statement heading should it appear? |
| Income-tax mapping | How should its amount affect the tax working paper? |
| Indirect-tax mapping | Does it represent a sale or purchase, at what treatment and recovery fraction? |
| Operational metadata | Which property, product, director, invoice, or asset explains it? |

Njord never treats an account called “Client Entertainment” as tax-disallowable merely because of its English name. Names are editable and translatable; legal treatment depends on facts and jurisdiction. The country pack requires an explicit stable mapping.

Mappings also have type constraints. A UK VAT sale mapping, for example, requires an Income account; a purchase mapping requires an Expense or Asset account. Computed statutory headings cannot receive account mappings. These checks prevent internally contradictory configuration while leaving substantive tax judgement to the preparer.

## Inclusion fractions and clean splits

The UK, Panama, and Taiwan income-tax mappings can carry an inclusion fraction. This is useful where an account has a stable, defensible proportion—for example, a consistently applied business-use allocation.

It is not a substitute for good account design. If different transactions in the same account have different legal character, split them into separate accounts or postings. A permanent 70% mapping on a mixed expense account can conceal which 30% was excluded and why.

The generic business-expense `business_use_percent` is factual metadata. A country pack's mapping determines how ledger activity enters that pack's working paper. The software deliberately does not equate the two.

## Indirect tax is not income tax

VAT, Panama ITBMS, and Taiwan business tax generally track tax on transactions rather than profit. The bookkeeping pattern therefore uses control accounts:

- tax charged to customers is normally a liability to the tax authority, not sales income;
- recoverable tax on purchases is normally separated from the expense or asset cost; and
- payment to or repayment from the authority clears the control balance.

A country working paper maps relevant sales and purchase accounts to explicit treatments and compares derived activity with the control account where the pack supports that check. Recovery can be full, partial, blocked, exempt, zero-rated, or outside scope depending on the configured treatment.

Do not confuse these pairs:

| Accounting or tax concept | Different concept |
|---|---|
| Zero-rated sale | Exempt sale |
| No tax shown | Outside the scope |
| Business purpose | Deductible for income tax |
| Tax charged on a receipt | Recoverable input tax |
| Depreciation in the accounts | Capital allowance or tax depreciation |
| Balanced tax-control account | Correct and filed return |

The ledger and evidence provide the audit trail. The mapping says how a working paper should group it. Neither proves that the selected legal treatment applies.

## What the current packs calculate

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

## Missing mappings should remain visible

There are two dangerous ways to handle an unmapped account:

1. Guess from its name or financial-statement class.
2. Silently include it in a plausible default category.

Njord does neither. Pack validation emits messages, and the working papers either show explicit warning rows or exclude the amount from the affected subtotal while telling the user. An incomplete subtotal is inconvenient but honest. A polished, silently guessed tax figure is worse.

Before relying on a working paper:

1. Reconcile the ordinary ledger and inspect the Trial Balance.
2. Confirm the accounting period and cut-off.
3. Review every active account without a required mapping.
4. Inspect large, unusual, related-party, capital, and mixed-purpose items.
5. Reconcile indirect-tax activity to its control account.
6. Review the pack's validation messages and documented unsupported cases.
7. Have the resulting treatment and filing obligations confirmed by a competent person for the jurisdiction.

## Working paper is a precise term

A *working paper* explains how recorded facts were grouped and transformed for review. It can be repeatable, internally checked, and well supported without being a tax return.

A filing system needs more: approved and frozen periods, complete legal disclosures, current taxonomy or form rules, validation against authority specifications, credentials, submission transport, acknowledgements, amendments, and retention of the exact artefact filed. Njord does not currently provide that layer.

Consequently, a country report being visible—or even free of database validation messages—means only that the configured data meet the report's implemented prerequisites. It does not mean the business has no other obligations, that every judgement is correct, or that anything has been filed.

Next: [How Jurisdiction Packs Work](How-Jurisdiction-Packs-Work).
