# Sales and Purchases Across Time

A cash purchase happens all at once: the thing is received and the money leaves the bank on the same day. Many business transactions do not. A customer may receive an invoice now and pay in thirty days; a supplier may deliver goods in December and collect in January.

Accrual accounting records the economic event when it occurs, then records settlement separately. This makes a period's income and expenses describe the work done in that period rather than the timing of bank transfers.

## The two stages

Suppose a UK company issues a £1,200 invoice comprising £1,000 of services and £200 of VAT.

On the invoice date:

| Account | Debit | Credit |
|---|---:|---:|
| Accounts receivable | £1,200 | |
| Service income | | £1,000 |
| VAT control | | £200 |

The asset called *accounts receivable* says that the customer owes the company £1,200. Income is recognised even though the bank has received nothing.

When the customer pays:

| Account | Debit | Credit |
|---|---:|---:|
| Bank | £1,200 | |
| Accounts receivable | | £1,200 |

The second transaction exchanges one asset—the claim against the customer—for another: cash. It does not create another £1,000 of income.

A supplier invoice is the mirror image. A £600 bill containing £500 of repairs and £100 of recoverable VAT records an expense and a liability on receipt. Paying it later reduces both bank and accounts payable; the payment does not create the expense again.

This is the essential difference between *accrual accounting* and cash-basis records. Njord's ledger can represent either pattern, but the shipped business packs are designed around explicit periods and accrual records. In particular, the supported UK company envelope uses ordinary accrual accounting and standard VAT invoice accounting.

## The ledger remains authoritative

Njord stores an invoice as two connected things:

1. A balanced ledger transaction records the monetary event.
2. Invoice metadata identifies the counterparty, invoice number, issue date, due date, direction, and the receivable or payable posting.

The metadata does not repeat the invoice amount. The amount comes from the linked ledger posting. Similarly, a payment allocation records only how much of a real payment posting settles a real invoice; it does not invent a second payment.

This separation matters. Reports cannot drift because somebody corrected the journal but forgot to correct a second invoice total. PostgreSQL also protects the connection in both directions: a direct SQL edit cannot quietly turn a linked receivable into an expense posting or change its amount while invoice metadata still depends on it.

## Parties, invoices, and control accounts

A *trade party* is a customer, a supplier, or both. Njord records the party's name, roles, optional company and VAT numbers, normal payment terms, and notes.

An invoice then records:

- a stable internal identifier and the supplier's or customer's invoice number;
- whether it is a receivable or a payable;
- its issue and due dates;
- the party;
- the ledger transaction; and
- the control account posting within that transaction.

The control account is normally Accounts Receivable for sales or Accounts Payable for purchases. It collects the outstanding amounts so that the Balance Sheet agrees with the invoice schedules.

Njord enforces the useful structural facts:

- a receivable must belong to a party marked as a customer and link to a positive posting in a non-placeholder asset account;
- a payable must belong to a supplier and link to a negative posting in a non-placeholder liability account;
- the invoice issue date must equal the linked transaction date;
- the due date cannot precede the issue date; and
- the same party cannot have two invoices with the same number in the same direction.

These are accounting-integrity rules, not assertions about contract law or the validity of an invoice.

## Allocating payments

An allocation connects an invoice to the posting which clears its control account. Its amount is positive even though the underlying posting has the sign appropriate to the payment.

This supports ordinary cases without distorting the ledger:

- one payment settling one invoice;
- a part-payment, leaving an invoice partly outstanding;
- one payment settling several invoices; and
- several payments settling one invoice.

Njord prevents allocations from exceeding either the invoice posting or the payment posting. It also checks the direction: a customer receipt must reduce a receivable, while a supplier payment must reduce a payable. If an amount needs to change, remove or revise the dependent allocation metadata as part of the same database transaction rather than severing its connection to reality.

### Example: one receipt, two invoices

A customer owes £900 on invoice A and £600 on invoice B, then pays £1,000. Record one £1,000 bank receipt against Accounts Receivable. Allocate £900 to A and £100 to B. The ledger says the customer balance fell by £1,000; the allocations explain that A is closed and B still has £500 outstanding.

There is no need to split the bank transaction merely to manufacture one transaction per invoice.

## Ageing

An ageing report answers two questions at a chosen date:

1. Which invoices were still unpaid?
2. How late were they relative to their due dates?

The UK pack provides separate **Aged Debtors** and **Aged Creditors** schedules. They show invoices not yet fully allocated, divided into current, 1–30, 31–60, 61–90, and 91-plus-day buckets. Payments dated after the report date do not rewrite the earlier position.

The Taiwan pack provides a combined receivables/payables ageing report, with gross, allocated, outstanding, and overdue-day information in Traditional Chinese. Both implementations derive the amounts from ledger postings and the settlement history; neither attempts to infer individual invoices from a control-account balance.

That last point is important. If Accounts Receivable says £10,000 but only £8,000 of properly linked invoices appears in the aged-debtors schedule, the discrepancy is a useful warning. It may indicate an untagged invoice, an unapplied receipt, or an incorrect control-account posting. Replacing the schedule with a guessed £10,000 total would hide the problem.

## Dates and cut-off

Several dates can matter to one sale:

| Date | What it describes |
|---|---|
| Supply or performance date | When goods or services were supplied |
| Invoice date | The identity and formal date of the invoice |
| Ledger date | When the economic event is recognised in the accounts |
| Due date | When payment is contractually expected |
| Payment date | When cash moves |
| Tax point or obligation date | When a jurisdiction's indirect-tax rule places the item in a return |

Njord's generic trade invoice requires its issue date to match its linked ledger date. The UK VAT working papers currently select transaction dates; they do not maintain VAT obligation periods or tax-point adjustments. If invoice date, supply date, and tax point differ, record the factual evidence and have the treatment reviewed rather than forcing the dates to agree merely to make a report look tidy.

At a period end, look particularly for:

- work completed but not yet invoiced;
- supplier costs incurred but not yet billed;
- invoices entered in the wrong period;
- receipts or payments posted directly to income or expense instead of clearing the control account; and
- payments which exist in the ledger but have not been allocated.

The first two may require accruals or deferred-income entries even though no trade invoice yet exists. Njord will preserve a balanced entry, but deciding when an economic obligation arose is accounting judgement.

## A reliable routine

For each credit sale or purchase:

1. Enter a complete, balanced transaction on the recognition date, using the correct receivable or payable control account.
2. Attach the party and invoice identity to that control posting.
3. Record later cash movement as a separate balanced transaction through the same control account.
4. Allocate the clearing posting to the invoice or invoices it settles.
5. Review the control-account balance against the ageing schedule at period end.

This keeps three questions separate: *what happened*, *who owes whom*, and *which payment settled which invoice*. That separation is what makes accrual reports auditable.

Next: [Expenses, Evidence, and Long-Lived Assets](Expenses-Evidence-and-Long-Lived-Assets) and [Reconciliation](Reconciliation).
