# Balance Sheet and Equity

A Balance Sheet is a snapshot of accounting position at one date. It reports assets controlled by the Book, liabilities owed by it, and equity attributable to its owner or owners.

It is a **stock** report: selecting 31 December includes every posting through the end of that day, not merely December’s activity. A [Profit & Loss](Profit-and-Loss) is the complementary **flow** report for an interval.

## The accounting identity

With complete valuations and the default account factor of `1`, Njord presents the familiar identity:

```text
Assets = Liabilities + Equity
```

“Equity” is the ledger’s residual claim, not automatically the price for which a business or household could be sold. It includes contributed capital, withdrawals or distributions recorded in Equity accounts, retained amounts explicitly posted there, and the net balance still sitting in Income and Expense accounts.

Consider a new company whose owner contributes £10,000, which then buys £2,000 of equipment for cash and earns £600 cash profit:

```text
Assets
  Bank                              8,600
  Equipment                         2,000
Total Assets                       10,600

Liabilities                             0
Equity
  Owner's Capital                  10,000
  Current Earnings                    600
Total Liabilities and Equity       10,600
```

Buying the equipment changes the composition of assets, not profit. Earning the £600 increases both Bank and Current Earnings.

## What Njord calculates

At the selected instant, Njord first totals each posting account in its native commodity. It then values that entire balance in the reporting currency effective on the report date, using the latest unit rate dated no later than that instant.

That is stock-report semantics. If a USD bank account contains USD 5,000 at year end, the whole USD 5,000 is translated at the year-end rate. The P&L instead translates individual flows at their transaction dates.

The displayed hierarchy follows the chart of accounts. Placeholder roots and groups contain descendant subtotals; only posting accounts contain ledger entries. Assets, Liabilities, and posted Equity accounts are shown with conventional positive presentation even though credits are stored as negative ledger amounts.

Income and Expense accounts are not listed individually on the Balance Sheet. Njord combines their balance through the report date into a computed Equity row named **Current Earnings**. This is the balance remaining in those accounts, not necessarily “this financial year’s profit.” Njord does not automatically close nominal accounts into retained earnings. If closing entries have never been posted, Current Earnings is cumulative from the beginning of the Book.

## Book value is not market value

The Balance Sheet is driven by postings. A house bought for £300,000 remains represented by the house account’s posted book balance unless a balanced accounting transaction changes it. Entering a £425,000 market estimate does not rewrite the ledger and does not change this report.

Similarly, the accounting carrying amount of machinery may reflect cost and separately posted depreciation rather than its auction price. A balance sheet can therefore be internally correct without describing current sale proceeds.

Use [Commodities, Valuation, and Net Worth](Commodities-Valuation-and-Net-Worth) when the question is “what are these assets estimated to be worth now?” Net Worth omits accounting Equity and subtracts liabilities from current asset estimates or fallbacks.

## Reporting currency and missing rates

The Book’s reporting currency is effective-dated. Changing it does not alter account denominations or old postings; a report dated before the change uses the currency then in force.

For a non-reporting-currency account, the Asset column retains the native balance and commodity. If no rate exists at or before the report date, the converted account value is unknown. Njord names the missing valuation and propagates that unknown into dependent totals instead of producing a credible-looking incomplete Balance Sheet. A zero native balance needs no rate.

## “Pre-tax” and “Post-tax” columns

The generic report applies each account’s non-negative `pretax` factor—labelled **Pretax fraction** in account settings—to its converted balance. The default is `1`; the database also permits values above `1`. If an account uses another value, the unadjusted balance appears in **Pre-tax**, and **Post-tax** is the balance multiplied by the factor. Otherwise Pre-tax is blank and Post-tax is the complete balance.

For example, a £100,000 pension account with a user-supplied factor of `0.75` appears as £100,000 Pre-tax and £75,000 Post-tax. This is a presentation estimate, not a calculation of an actual tax liability. Section totals and Current Earnings use the adjusted figures. Country-pack tax reports are separate.

Because that factor adjusts individual accounts without posting a balanced remeasurement, non-unit factors can make the displayed Post-tax Assets differ from displayed Post-tax Liabilities and Equity. The underlying unadjusted ledger still balances; use factors only when that deliberately adjusted view is wanted, not for a formal book-value Balance Sheet.

## Reading equity sensibly

Equity answers “what net amount is represented by the accounting records?” Its interpretation depends on the Book:

- for a household, it may resemble accumulated opening wealth, contributions, withdrawals, and earnings;
- for a company, share capital, retained earnings, reserves, and distributions have distinct legal meanings; and
- a negative balance may indicate accumulated losses or an insolvent accounting position, but legal insolvency requires a broader assessment.

The underlying accounting equality is guaranteed by double-entry structure, not by the labels being economically correct. A £1,000 purchase posted to Equipment rather than Repairs still balances. Use the [Trial Balance](Trial-Balance-Debits-and-Credits) to inspect unadjusted debit and credit balances, [Reconciliation](Reconciliation) to compare external evidence, and the [Period-End Review](Period-End-Review) before relying on the statement.
