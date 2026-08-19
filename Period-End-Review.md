# Period-End Procedures

Period end is a disciplined review of the ledger at a chosen date. It is not a piece of arithmetic and, in current Njord, it is not a button that freezes the Book.

The core reports are live SQL queries. Adding, deleting, or changing a backdated transaction changes any historical report that includes it. Jurisdiction packs can record a period status such as Open, Prepared, Filed, or Closed, but those status rows describe workflow; they do not lock the general ledger against later postings.

If an immutable audit snapshot or formal lock is required, current Njord does not provide one. Preserve an external export and backup, control write access, and document any later adjustment.

## 1. Define the reporting boundary

Choose the final calendar date and the accounting basis being used. The report UI treats As of and To dates as inclusive through the end of that day.

Generic period reports initially use the current calendar year. A pack-specific report may instead select a configured period containing today, the latest past period, or the nearest future period according to its SQL policy. Confirm the displayed From, To, and reporting currency rather than assuming the default is the period you intend to review.

The reporting currency is effective-dated. A change affects reports from its effective date onward but does not rewrite account commodities or postings.

## 2. Complete and classify transactions

Check that all relevant sales, purchases, receipts, payments, fees, payroll items, transfers, financing, owner movements, and other events have been entered once and dated correctly. Njord guarantees that a committed transaction has at least two non-zero lines and balances independently in each commodity; it cannot know that an omitted invoice exists.

Review suspense, uncategorised, or unusually large accounts if the chart uses them. Inspect transaction descriptions and split-line memos where the business purpose is not evident. Distinguish an Expense from an Asset: machinery is not made an Expense merely because cash left the bank.

Where the chosen accounting policy requires them, enter accruals, prepayments, depreciation, inventory adjustments, bad debts, foreign-exchange adjustments, and similar matters as ordinary balanced transactions. Njord does not manufacture these entries from report presentation.

## 3. Reconcile external evidence

Use [Reconciliation](Reconciliation) for bank, card, loan, and other statement-backed postings. Every new posting begins unreconciled. Removing its unreconciled marker records completion; changing its account or amount marks it unreconciled again.

Reconciliation establishes agreement with an external statement line by line. It is distinct from transaction balance: a fabricated or duplicated transaction can be perfectly balanced, and a genuine transaction can remain unreconciled.

Also compare receivables and payables with invoice records, physical cash with counted cash, loans with lender statements, and securities or commodities with custodian quantities.

## 4. Complete valuations

For every non-zero account outside the reporting currency, ensure that a unit rate exists at or before the relevant report date. Flow reports translate individual postings using rates at their transaction times; stock reports translate closing native balances at the as-of rate.

For unique fixed assets, decide whether a current total estimate is required for Net Worth and record it with an appropriate date and source. A missing estimate falls back to book value when the account is already in the reporting currency, but Njord warns that it is not a market observation.

Resolve every **Missing valuations** message from appropriate evidence. Completeness-preserving totals remain unknown when a required rate is absent. See [Asset Valuation and Net Worth](Commodities-Valuation-and-Net-Worth) and [Valuation Sources and Price Synchronisation](Valuation-Sources-and-Price-Synchronisation).

## 5. Read the reports as a set

Start with the [Trial Balance](Trial-Balance-Debits-and-Credits). Its Debit and Credit totals should agree; PostgreSQL’s deferred balance constraint makes a Difference row abnormal. Equality proves structural balance, not correct classification or completeness.

Then review:

- [Profit and Loss Statement](Profit-and-Loss): compare income, expenses, margins, and unusual movements with expectations and prior periods;
- [Balance Sheet](Balance-Sheet-and-Equity): investigate implausible cash, receivable, payable, tax, loan, fixed-asset, and equity balances;
- [Cash Flow Statement](Cash-Flow): confirm beginning cash, classified movement, and ending cash, while remembering the generic account-class classification limitation; and
- [Net Worth](Commodities-Valuation-and-Net-Worth), where relevant: inspect each valuation source and date rather than trusting only the total.

The generic Pre-tax/Post-tax presentation is driven by each account’s user-supplied factor. It is not a tax return. Review statutory and tax working papers in the applicable country pack separately, including their setup and validation messages.

## 6. Preserve the reviewed state

Once satisfied:

- record who performed the review, the date, the boundary, material judgements, and unresolved items outside the ledger;
- preserve the reports as printed or saved browser output, or extract the underlying data with trusted operator tooling;
- take and test a database backup according to [Backup, Restore, and Maintenance](Protecting-and-Maintaining-Data); and
- restrict write access appropriately while reports are being used externally.

If a later correction is necessary, post or edit it transparently, repeat the affected reconciliation and reports, and retain both the reason and the superseded evidence. A country-pack period status may help track that process, but setting it to Closed does not enforce a posting lock.

The objective is not to make every balance look tidy. It is to know which balances are supported, which judgements were made, and which uncertainties remain.
