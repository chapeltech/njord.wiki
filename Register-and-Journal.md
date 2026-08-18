# Register and Journal

The account register and General Journal show the same ledger from different directions. Use the register for daily entry and account-centred review; use the Journal to inspect the complete double entry across the Book.

## The register

Open a posting account from **Accounts**. The account selector in the register heading changes which account is open. The six columns are fixed:

| Column | Meaning |
|---|---|
| Date | The transaction date. |
| Description | The event's shared description, or the relevant posting memo where applicable. |
| Transfer | The other account in a two-posting transaction; `-- Split Transaction --` when there are more postings. |
| Deposit | A positive posting to the open account. |
| Withdrawal | The magnitude of a negative posting to the open account. |
| Balance | The running total in the account's native commodity. |

“Deposit” and “Withdrawal” are register labels for sign. They are most intuitive in a bank account. In a liability account, a card purchase normally makes the balance more negative and a repayment makes it less negative; read the running balance as well as the column heading.

The register contains no Actions column, internal transaction identifier, or reconciliation flag. Click a row itself to edit it. Internal identities still exist so the browser can patch stable rows and SQL can replace the intended transaction, but they are implementation details rather than user vocabulary.

## Inline editing

A selected simple row becomes six inline cells. Its Transfer menu contains real posting accounts and `-- Split Transaction --`. If the transaction already has a Transfer account, there is no **Select account** escape hatch; select another real account if the classification was wrong.

The keyboard contract is:

- `Enter` records the entire active transaction.
- `Tab` and `Shift+Tab` move between fields.
- `Escape` restores only the active field to the value captured when it received focus.

There is deliberately no transaction-level Save or Cancel button. A failed database mutation leaves the fields open so the problem can be corrected. A successful save reloads canonical SQL data and closes an expanded transaction.

Selecting a clean row is purely local and should not flash or replace the page with a loading panel. If you click a different row while the active row is dirty, Njord attempts to save the edit, reloads the register after success, and then opens the most recently selected destination. During that short saving/refreshing sequence the table remains mounted and only its controls are locked. A rejected edit remains open.

The footer is the new-transaction editor. When an existing row is active, a **New transaction** footer lets you return to new entry. New and existing transactions use the same `Enter`-to-record rules.

## Descriptions and memos

A transaction description identifies the whole event: `March mortgage payment`, `Weekly groceries`, or `Invoice 1042`. A posting memo qualifies one line inside a split: `Principal`, `Interest`, or `Bank fee`.

For an ordinary two-posting transaction, one description is normally enough and line memos are unnecessary. For a split transaction, the shared description remains on the transaction while distinct memos can explain individual postings. The General Journal displays both at their appropriate levels.

## The General Journal

Choose **Journal** in the Book navigation. Each transaction occupies a group of rows. Date and description appear on its first row; every row then shows reconciliation indicator, Account, Memo, Debit, and Credit.

Njord stores positive posting amounts as debits and negative amounts as credits. The familiar effects are:

| Account class | Debit usually | Credit usually |
|---|---|---|
| Asset | increases | decreases |
| Expense | increases | decreases |
| Liability | decreases | increases |
| Equity | decreases | increases |
| Income | decreases | increases |

This is a classification system, not a moral judgement and not a claim that debit always means money received. A GBP 42.60 grocery purchase is:

| Account | Debit | Credit |
|---|---:|---:|
| Groceries | 42.60 | |
| Everyday Current Account | | 42.60 |

A GBP 3,200 salary receipt is:

| Account | Debit | Credit |
|---|---:|---:|
| Everyday Current Account | 3,200.00 | |
| Salary | | 3,200.00 |

Across a valid single-currency transaction, total debits equal total credits. Njord's actual constraint is stated more generally: signed postings sum to zero separately for every commodity.

The Journal is currently a read-only inspection view. Edit a transaction from one of its account registers. The `R` indicator appears on a reconciled **posting**, not automatically on every line in its transaction; [Reconciliation](Reconciliation) explains why.

## Which view should you use?

Use a register when you want to answer “what happened to this bank account?” or enter transactions in the style of a bank statement. Use the Journal when you want to answer “what were all the postings generated by this event?” or verify that a complex classification has the intended debit and credit structure. Reports answer a third question: “what do these postings mean under a particular statement or tax interpretation?”

Next: [Split Transactions](Split-Transactions).
