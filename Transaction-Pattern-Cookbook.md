# Transaction Pattern Cookbook

These examples show the shape of common entries. They are patterns, not a substitute for deciding what actually happened. Dates, evidence, tax treatment, currency conversion, and the distinction between an expense and an asset still require facts.

Each table is balanced: total debits equal total credits. In an account register, Njord presents the same entry as a Deposit or Withdrawal relative to the account being viewed. In a split transaction, every row is one posting and the final blank row carries the balancing suggestion.

## Moving money without earning or spending it

Moving £500 from a current account to savings changes where cash is held, not profit.

| Account | Debit | Credit |
|---|---:|---:|
| Savings account | £500 | |
| Current account | | £500 |

The transfer should not pass through an Income or Expense account. The same principle applies when moving money between two bank accounts owned by one business.

## Owner funding and drawings

An owner contributes £2,000 to a new business:

| Account | Debit | Credit |
|---|---:|---:|
| Bank | £2,000 | |
| Owner's capital | | £2,000 |

The bank balance rises, but the contribution is normally Equity rather than sales Income. Money later withdrawn by the owner is the reverse—debit an appropriate drawings or capital account and credit Bank—unless the facts instead make it salary, a dividend, loan repayment, or reimbursed expense. Those alternatives have different legal and tax consequences.

## A cash sale

A customer pays £75 immediately for a service:

| Account | Debit | Credit |
|---|---:|---:|
| Bank | £75 | |
| Service income | | £75 |

If £15 of the receipt is tax collected for an authority rather than the business's revenue, split it:

| Account | Debit | Credit |
|---|---:|---:|
| Bank | £75 | |
| Service income | | £60 |
| Indirect-tax control | | £15 |

Use the applicable pack's explicit mapping and evidence records; an account name alone does not establish the tax treatment.

## A sale on credit, then payment

When a £1,000 invoice is issued:

| Account | Debit | Credit |
|---|---:|---:|
| Accounts receivable | £1,000 | |
| Service income | | £1,000 |

When the customer pays:

| Account | Debit | Credit |
|---|---:|---:|
| Bank | £1,000 | |
| Accounts receivable | | £1,000 |

Income is recorded once, when recognised. The receipt merely exchanges a claim on the customer for cash. Business Books may link the first control-account posting to an invoice and allocate the second posting to it; see [Sales and Purchases Across Time](Sales-and-Purchases-Across-Time).

## A purchase paid immediately

Office supplies costing £48:

| Account | Debit | Credit |
|---|---:|---:|
| Office supplies expense | £48 | |
| Bank | | £48 |

If a recoverable tax component is present, separate the expense from the tax-control asset rather than treating the whole gross payment as an expense.

## A supplier bill, then payment

When a £600 repair invoice is recognised:

| Account | Debit | Credit |
|---|---:|---:|
| Repairs expense | £600 | |
| Accounts payable | | £600 |

When it is paid:

| Account | Debit | Credit |
|---|---:|---:|
| Accounts payable | £600 | |
| Bank | | £600 |

The payment clears a Liability; it does not create the repair expense a second time.

## A credit-card purchase and its settlement

Buying £90 of fuel on a business credit card:

| Account | Debit | Credit |
|---|---:|---:|
| Travel expense | £90 | |
| Credit-card liability | | £90 |

Paying £90 from the bank later:

| Account | Debit | Credit |
|---|---:|---:|
| Credit-card liability | £90 | |
| Bank | | £90 |

Posting the settlement to Travel again would double the expense.

## Borrowing and repaying a loan

Receiving a £20,000 loan:

| Account | Debit | Credit |
|---|---:|---:|
| Bank | £20,000 | |
| Loan liability | | £20,000 |

A later £550 payment containing £400 principal and £150 interest is a split:

| Account | Debit | Credit |
|---|---:|---:|
| Loan liability | £400 | |
| Interest expense | £150 | |
| Bank | | £550 |

Only the interest affects Profit & Loss. The principal reduces the Balance Sheet liability.

## Buying a long-lived asset

A machine bought for £12,000 cash:

| Account | Debit | Credit |
|---|---:|---:|
| Machinery at cost | £12,000 | |
| Bank | | £12,000 |

This records an Asset rather than consuming £12,000 as an immediate operating expense. If the accounting policy calls for £200 monthly depreciation:

| Account | Debit | Credit |
|---|---:|---:|
| Depreciation expense | £200 | |
| Accumulated depreciation | | £200 |

Njord does not create depreciation merely because time passes. A dated market estimate is also not a depreciation posting; see [Expenses, Evidence, and Long-Lived Assets](Expenses-Evidence-and-Long-Lived-Assets).

## A prepayment

Paying £1,200 for twelve months of insurance in advance can initially record an Asset:

| Account | Debit | Credit |
|---|---:|---:|
| Prepaid insurance | £1,200 | |
| Bank | | £1,200 |

One month is then recognised:

| Account | Debit | Credit |
|---|---:|---:|
| Insurance expense | £100 | |
| Prepaid insurance | | £100 |

This makes each period bear the cost it consumed. The appropriate schedule and materiality policy are matters for the Book's accounting basis.

## An accrual

At period end, £300 of professional work has been received but not billed:

| Account | Debit | Credit |
|---|---:|---:|
| Professional fees | £300 | |
| Accrued expenses | | £300 |

When the estimate is no longer needed, reverse or settle it according to the later invoice and the chosen accounting procedure. Do not leave both an unreversed accrual and the full supplier invoice in expenses.

## A refund or correction

A supplier refunds a £40 expense previously paid in the same period:

| Account | Debit | Credit |
|---|---:|---:|
| Bank | £40 | |
| Relevant expense | | £40 |

That is usually clearer than deleting the original event: both purchase and refund remain visible. For a data-entry error with no real-world event, correct the original transaction instead. Reconciled postings reopen when their account or amount changes, so review them again.

## A house and mortgage

Buying a £300,000 property using £75,000 cash and a £225,000 mortgage:

| Account | Debit | Credit |
|---|---:|---:|
| Property at cost | £300,000 | |
| Bank | | £75,000 |
| Mortgage liability | | £225,000 |

The property is one identifiable fixed asset; it need not be represented as 300,000 currency-like units. A later external estimate belongs in the account-valuation side table and affects valuation-aware Net Worth, not the historical-cost Balance Sheet. Mortgage principal and interest remain separate when payments are recorded.

## Before recording an unfamiliar pattern

Ask four questions:

1. What resources, obligations, income, expenses, or owner interests changed?
2. Did the economic event happen now, or did only cash move now?
3. Is any amount held for, recoverable from, or owed to another party?
4. What evidence and jurisdiction-specific mapping will a later reviewer need?

Then enter one balanced transaction whose postings answer those questions. A balanced entry is structurally valid; it is not automatically factually or legally correct.

For keyboard behaviour, see the [Register Keyboard Reference](Register-Keyboard-Reference). For the principles behind the entries, begin with [Your First Transaction](Your-First-Transaction).
