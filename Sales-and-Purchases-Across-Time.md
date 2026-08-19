# Receivables, Payables, and Accrual Accounting

Cash transactions combine recognition and payment. Credit transactions separate them: an invoice may be issued or received in one period and settled in another. Accrual accounting records the economic event when it occurs and settlement when cash moves. Period income and expenses therefore follow activity rather than bank timing.

The ledger transactions can be entered in the browser. Structured parties, invoices, and payment allocations currently lack complete browser editors and require authorised SQL; see [Current Limitations](Current-Limitations-and-Future-Work).

## Recognition and settlement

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

The second transaction exchanges the customer receivable for cash. It creates no additional income.

A supplier invoice is the mirror image. A £600 bill containing £500 of repairs and £100 of recoverable VAT records an expense and a liability on receipt. Paying it later reduces both bank and accounts payable; the payment does not create the expense again.

Njord can represent cash or accrual records. The business packs use explicit periods and accrual records; the supported UK company scope also assumes standard VAT invoice accounting.

## Ledger and invoice records

Njord stores an invoice as two connected things:

1. A balanced ledger transaction records the monetary event.
2. Invoice metadata identifies the counterparty, invoice number, issue date, due date, direction, and the receivable or payable posting.

The metadata does not repeat the invoice amount. The amount comes from the linked ledger posting. Similarly, a payment allocation records only how much of a real payment posting settles a real invoice; it does not invent a second payment.

This separation prevents a corrected journal from diverging from a duplicated invoice total. PostgreSQL protects both sides of the link: direct SQL cannot convert a linked receivable into an expense posting or change its amount while dependent invoice metadata remains.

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

These constraints protect accounting integrity; they do not establish contractual validity.

## Payment allocation

An allocation connects an invoice to the posting which clears its control account. Its amount is positive even though the underlying posting has the sign appropriate to the payment.

Supported allocation patterns include:

- one payment settling one invoice;
- a part-payment, leaving an invoice partly outstanding;
- one payment settling several invoices; and
- several payments settling one invoice.

Njord prevents allocations from exceeding the invoice or payment posting. A customer receipt must reduce a receivable; a supplier payment must reduce a payable. Change dependent allocations in the same database transaction as the underlying amount.

### Example: one receipt, two invoices

A customer owes £900 on invoice A and £600 on invoice B, then pays £1,000. Record one £1,000 bank receipt against Accounts Receivable. Allocate £900 to A and £100 to B. The ledger says the customer balance fell by £1,000; the allocations explain that A is closed and B still has £500 outstanding.

One bank transaction may therefore settle several invoices.

## Ageing

An ageing report answers two questions at a chosen date:

1. Which invoices were still unpaid?
2. How late were they relative to their due dates?

The UK pack provides separate **Aged Debtors** and **Aged Creditors** schedules. They show invoices not yet fully allocated, divided into current, 1–30, 31–60, 61–90, and 91-plus-day buckets. Payments dated after the report date do not rewrite the earlier position.

The Taiwan pack provides a combined receivables/payables ageing report, with gross, allocated, outstanding, and overdue-day information in Traditional Chinese. Both implementations derive the amounts from ledger postings and the settlement history; neither attempts to infer individual invoices from a control-account balance.

If Accounts Receivable is £10,000 but linked invoices total £8,000, the difference identifies an untagged invoice, unapplied receipt, or incorrect control posting. Njord does not replace invoice detail with the control-account total.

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

Njord's generic trade invoice requires its issue date to match its linked ledger date. The UK VAT working papers select transaction dates; they do not maintain VAT obligation periods or tax-point adjustments. Where invoice, supply, and tax-point dates differ, retain the factual dates and review the treatment.

At a period end, look particularly for:

- work completed but not yet invoiced;
- supplier costs incurred but not yet billed;
- invoices entered in the wrong period;
- receipts or payments posted directly to income or expense instead of clearing the control account; and
- payments which exist in the ledger but have not been allocated.

The first two may require accrual or deferred-income entries without a trade invoice. Njord enforces balance; recognition remains an accounting judgement.

## Operating procedure

For each credit sale or purchase:

1. Enter a complete, balanced transaction on the recognition date, using the correct receivable or payable control account.
2. Attach the party and invoice identity to that control posting.
3. Record later cash movement as a separate balanced transaction through the same control account.
4. Allocate the clearing posting to the invoice or invoices it settles.
5. Review the control-account balance against the ageing schedule at period end.

This procedure separates the economic event, the debtor or creditor, and the settlement history.

Related procedures: [Expense Evidence and Capital Expenditure](Expenses-Evidence-and-Long-Lived-Assets) and [Reconciliation](Reconciliation).
