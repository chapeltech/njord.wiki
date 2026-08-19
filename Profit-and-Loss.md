# Profit and Loss Statement

A Profit and Loss statement (P&L, or income statement) reports income, expenses, and the resulting profit or loss for a period.

This is a **flow** report. A P&L for 1 January to 31 March includes only that interval. A [Balance Sheet](Balance-Sheet-and-Equity), by contrast, is a **stock** report: it accumulates the position up to one date.

## Report contents

![The Profit and Loss report showing hierarchical income and expense accounts](images/profit-and-loss.png)

*Income and expenses retain the chart-of-accounts hierarchy.*

Njord reads postings to Income and Expense accounts in the selected period. It presents ordinary credit balances in Income as positive revenue and ordinary debit balances in Expenses as positive costs. The final row is:

```text
Net Profit = Income - Expenses
```

A negative result is labelled **Net Loss**. Accounts appear under their SQL-defined hierarchy, so a structure such as `Expenses › Premises › Repairs` remains visible rather than becoming a flat alphabetical list.

The generic P&L initially selects the current calendar year through today. The From and To fields can select another range, and the final calendar day is included in full. A pack-specific period report may instead use that pack’s configured accounting or fiscal period.

## An accrual example

Suppose a consultancy does the following in March:

- issues a £1,200 invoice for work already performed, posting Income against Accounts Receivable;
- incurs £300 of rent; and
- receives the customer’s money in April.

The March P&L reports £1,200 of income, £300 of expense, and £900 of profit. The April receipt exchanges one asset—Accounts Receivable—for another—Bank—so it does not create April income.

That is accrual accounting: economic activity is recorded when earned or incurred, not necessarily when cash moves. If instead the Book records income only when paid, the report naturally follows those postings. Njord does not invent an accounting basis behind the ledger.

This distinction is why profit and cash often differ. Credit sales, unpaid bills, loan principal, asset purchases, depreciation, prepayments, and owner contributions can all move one without moving the other. See the [Cash Flow Statement](Cash-Flow).

## Reporting currency

Every account is denominated in a currency or other commodity, while the Book has an effective-dated reporting currency. For a P&L:

- the destination reporting currency is the one effective at the end of the selected period;
- each foreign-currency posting is converted using the latest unit rate available at that posting’s timestamp; and
- the original commodity total is also shown when it differs from the reporting currency.

Converting each flow when it occurred is intentional. Summing 100 USD earned in January and 100 USD earned in June, then applying one December rate, would manufacture a different result.

If a required rate is absent, Njord reports a **Missing valuations** message. The affected converted value and any total depending on it remain unavailable: SQL uses a completeness-preserving sum rather than silently omitting the unknown amount.

## Pre-tax and post-tax presentation

These labels have a precise but limited meaning in the current core report. Each account has a non-negative `pretax` factor—labelled **Pretax fraction** in account settings—defaulting to `1`. The database currently permits values above `1` as well as values between `0` and `1`. Njord computes:

```text
Post-tax presentation = converted account total × pretax fraction
```

When the fraction is not `1`, the unadjusted amount appears in **Pre-tax** and the adjusted amount in **Post-tax**. When it is `1`, Pre-tax is blank and Post-tax contains the full amount. Group totals and Net Profit use the adjusted amounts.

For example, a converted account total of £1,000 with a factor of `0.8` is displayed as £1,000 Pre-tax and £800 Post-tax. This is a user-supplied account-level presentation assumption. It is **not** a corporation-tax computation, does not apply tax bands or reliefs, and does not decide whether a particular posting is allowable. Jurisdiction-specific working papers make their own classifications; see [Accounting Profit and Taxable Profit](Accounting-Profit-and-Taxable-Profit).

The generic Cash Flow report does not apply this factor, despite sharing the same generic column vocabulary.

## Interpretation and limitations

A plausible P&L means that the recorded Income and Expense postings produce those numbers. It does not prove that:

- every invoice or expense was recorded;
- an item was assigned to the right account or period;
- capital expenditure was correctly distinguished from an expense;
- the tax treatment is correct; or
- the corresponding cash has been reconciled.

Use the report as a structured reading of the ledger, then investigate unexpected movements at account level. Before relying on a finished period, follow the [Period-End Procedures](Period-End-Review) and compare the result with the [Balance Sheet](Balance-Sheet-and-Equity).
