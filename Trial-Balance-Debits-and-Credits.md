# Debits, Credits, and the Trial Balance

A Trial Balance lists every account balance in one of two columns—Debit or Credit—and totals those columns. It is the compact structural check behind the financial statements.

Debit and credit do not mean good and bad, incoming and outgoing, or positive and negative bank activity. They are the two sides of the accounting system. Njord stores a debit posting as a positive amount and a credit posting as a negative amount.

## Normal balance direction

The five account classes normally behave as follows:

| Account class | Increase | Usual balance |
|---|---|---|
| Asset | Debit | Debit |
| Expense | Debit | Debit |
| Liability | Credit | Credit |
| Equity | Credit | Credit |
| Income | Credit | Credit |

“Usual” is not “mandatory.” A bank overdraft may leave an asset account with a credit balance; a refund can leave an expense account with a credit balance. Njord reports the sign that exists rather than forcing it into the conventional side.

## A small ledger

Suppose an owner contributes £1,000 cash, the Book makes a £200 cash sale, buys £120 of equipment, and pays £50 rent. The resulting Trial Balance is:

| Account | Debit | Credit |
|---|---:|---:|
| Bank | 1,030 | |
| Equipment | 120 | |
| Rent Expense | 50 | |
| Sales Income | | 200 |
| Owner's Capital | | 1,000 |
| **Total** | **1,200** | **1,200** |

The equipment purchase moved value between two Asset accounts, so it changed neither total debits nor total credits. Rent created an Expense debit and reduced the Bank debit. The sale increased Bank and created an Income credit.

See [Recording a Transaction](Your-First-Transaction) for transaction entry and [Split Transactions](Split-Transactions) for entries with more than two postings.

## Transaction balance invariant

Every stored transaction must contain at least two distinct, non-zero posting lines and must sum to zero independently in every commodity involved. PostgreSQL checks this with deferred constraints: all lines may be edited within one database transaction, but an incomplete or unbalanced result cannot be committed.

The per-commodity rule matters. A posting of `+100 USD` does not balance a posting of `-80 GBP`, even if a market rate makes them economically similar. Acquiring foreign currency or a security requires balanced quantity and consideration legs in the commodities used; valuation data never substitutes for transaction integrity.

Because the invariant applies whether data arrived through the browser or direct SQL, a Difference row should not occur in normal operation. If it does, treat it as evidence of damaged or legacy data and investigate rather than posting a compensating mystery amount.

## Report calculation

The Trial Balance is a dated stock report. For each account, Njord:

1. accumulates its native balance through the end of the selected calendar day;
2. chooses the Book’s reporting currency effective on that date;
3. applies the latest unit rate available at or before that date; and
4. places a positive converted balance under Debit or the absolute value of a negative balance under Credit.

Balances in another commodity retain a native quantity label. Since every account in one commodity uses the same dated rate, conversion preserves the equality of the two sides.

If a non-zero foreign balance lacks a rate, Njord reports the missing valuation. Completeness-preserving totals become unavailable rather than silently excluding that account. Do not interpret an absent Difference row as proof of equality when the totals themselves are unavailable.

## Interpretation of equal totals

Equal totals establish that recorded postings satisfy the double-entry arithmetic. They do not establish that:

- a genuine transaction was recorded at all;
- the date, amount, account, counterparty, or description is correct;
- an Asset was not mistaken for an Expense;
- a duplicate transaction was not entered twice;
- bank and supplier records agree with the ledger; or
- accounting and tax policies were applied correctly.

A perfectly balanced payment can still be posted to “Repairs” when it bought machinery. It will produce a plausible Trial Balance and misleading [Profit and Loss Statement](Profit-and-Loss) and [Balance Sheet](Balance-Sheet-and-Equity).

The Trial Balance is therefore an early control, not a final opinion. Follow it with [Reconciliation](Reconciliation), analytical review of the statements, and [Period-End Procedures](Period-End-Review).
