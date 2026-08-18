# Cash Flow

A Cash Flow report explains changes in cash during a period. It is neither a list of all transactions nor another form of the Profit & Loss report. Its purpose is to show where cash came from, where it went, and whether the opening balance reconciles to the closing balance.

Profit records Income and Expenses when posted; cash flow records movements involving accounts explicitly designated as cash or cash equivalents. A profitable business can consume cash while customers remain unpaid, and a loss-making business can receive cash by borrowing.

## The three activities

Njord groups the non-cash side of each cash transaction by account class:

- **Operating Activities** — Income and Expense accounts;
- **Investing Activities** — Asset accounts; and
- **Financing Activities** — Liability and Equity accounts.

For example:

| Transaction | Cash movement | Current classification |
|---|---:|---|
| Cash sale posted to Sales Income | +£500 | Operating |
| Rent paid from Bank | -£150 | Operating |
| Machine bought from Bank | -£2,000 | Investing |
| Loan proceeds deposited in Bank | +£10,000 | Financing |
| Owner withdrawal paid from Bank | -£300 | Financing |

A split transaction can contribute to more than one activity. If a payment contains loan principal and interest, the Liability counter-posting is Financing and the Interest Expense counter-posting is Operating.

Transfers whose lines are all marked cash accounts have no reportable non-cash side and are omitted. Moving £1,000 from Current Account to Savings changes where cash is held but not total cash.

## Cash accounts are explicit

Njord does not assume that every Asset account represents cash. Each included account must have a row in the SQL-owned `cash_accounts` set. It must be a non-placeholder Asset account, but it may use any suitable account kind.

If no account has been marked, the report page says:

> Mark at least one asset account as a cash account for Cash Flow reporting.

This explicit configuration prevents a house, trade receivable, gold holding, or machine from being mistaken for cash merely because it is an Asset.

## A direct, mechanical report

The generic Cash Flow report uses a deliberately simple classification rule: it looks at the account class of every non-cash posting in a transaction containing cash. It does not maintain a separate cash-flow category, infer intent from descriptions, or construct an indirect statement beginning with accounting profit.

That rule is transparent, but not sufficient for every formal reporting case. In particular, a customer payment posted against Accounts Receivable has an Asset counter-posting and is therefore currently classified as **Investing**, although a conventional statement normally treats customer receipts as Operating. The same issue can arise with other working-capital assets.

Review such rows before using the report externally. The report describes the current SQL rule exactly; it is not yet a substitute for a standards-specific cash-flow mapping.

## Reconciliation within the report

The final section shows:

```text
Cash at Beginning of Period
Net Increase (or Decrease) in Cash
Cash at End of Period
```

Beginning cash is the cumulative converted movement before the From timestamp. Ending cash is the cumulative converted movement through the final instant of the To date. The date picker includes the whole final calendar day.

Cash-to-cash transfers in the same commodity cancel before conversion. The reconciliation is derived from marked cash-account postings; it does not mean that the bank statement has been [reconciled](Reconciliation). Statement reconciliation is a separate posting-level workflow.

## Currency conversion

The destination currency is the Book reporting currency effective at the period end. Each cash movement and non-cash counterpart is converted using the latest unit rate available at its transaction timestamp. This matches flow-report semantics rather than valuing all historical movements at the closing rate.

If a required rate is missing, the affected result remains unknown and the page names the accounts or movements needing valuations. Dependent totals are not allowed to look complete by dropping unknown values.

The generic table includes columns labelled Pre-tax and Post-tax because it shares a report vocabulary with other statements. The current Cash Flow implementation leaves Pre-tax empty and puts the full converted cash movement in Post-tax; it does **not** apply the account `pretax` factor or calculate tax paid.

## Cash flow versus profit

An invoice can create profit without cash. Buying equipment consumes cash without being an immediate Expense. Borrowing creates cash without Income; repaying principal consumes cash without Expense. Depreciation creates Expense without a current cash payment.

Read [Profit & Loss](Profit-and-Loss) and Cash Flow together, then use the [Balance Sheet](Balance-Sheet-and-Equity) to locate the difference in receivables, payables, assets, debt, or equity. The [Period-End Review](Period-End-Review) brings the three reports into one checking sequence.
