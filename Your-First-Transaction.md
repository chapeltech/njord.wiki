# Your First Transaction

Open **A Demo Household**, choose **Accounts**, and open **Everyday Current Account**. The row at the foot of the register is a new transaction. We will record a GBP 42.60 grocery purchase paid from this bank account.

Enter:

| Field | Value |
|---|---|
| Date | The purchase date |
| Description | `Groceries` or a more useful description such as `Weekly groceries — Market Street` |
| Transfer | `Groceries` |
| Withdrawal | `42.60` |

Leave **Deposit** empty and press `Enter`. On success, the editor folds back into a normal register row and the canonical ledger is reloaded from PostgreSQL.

## What Njord recorded

The register showed one row because you were looking from one account's point of view. The transaction itself has two **postings**:

| Account | Amount | Interpretation |
|---|---:|---|
| Everyday Current Account | -42.60 GBP | The asset decreased. |
| Groceries | +42.60 GBP | Expense accumulated. |
| **Sum** | **0.00 GBP** | The transaction is balanced. |

The transaction supplies the shared date and description. Each posting supplies an account, an amount, and—when needed in a split transaction—its own memo.

Njord's stored sign convention is simple: a positive posting is a debit and a negative posting is a credit. The account register translates positive and negative amounts into the friendlier **Deposit** and **Withdrawal** columns from the perspective of the account being viewed. Debits and credits are not synonyms for increases and decreases across every account class; [Register and Journal](Register-and-Journal) develops that distinction.

## Three ordinary patterns

Use the column appropriate to the open account:

| Event in a bank register | Transfer account | Register amount | Counter-posting |
|---|---|---:|---:|
| Pay for groceries | Groceries | Withdrawal 42.60 | Groceries +42.60 |
| Receive salary | Salary | Deposit 3,200.00 | Salary -3,200.00 |
| Move cash to savings | Rainy Day Savings | Withdrawal 500.00 | Savings +500.00 |

The third event is not an expense. Both accounts are assets; value merely moved between them. Likewise, paying a credit-card balance is generally a transfer from a bank asset to a liability, not a second recording of the purchases originally charged to the card.

## Why the transaction must balance

Every recorded event has to say both where value went and where it came from. Njord enforces the stronger database invariant that postings sum to zero **for each commodity** in the transaction. This prevents a GBP amount from being made to balance accidentally against a USD amount or a quantity of shares.

The ordinary Transfer editor constructs the reciprocal posting in SQL. The browser does not perform accounting arithmetic. If you enter a withdrawal of 42.60, choose Groceries, and press `Enter`, PostgreSQL receives the simple intent and derives the `+42.60` counter-posting.

Balancing is necessary but not sufficient. This transaction would also balance if you chose **Dining Out**, entered 24.60 instead of 42.60, or used yesterday's date. Those are factual errors that no balancing rule can discover. Review and reconciliation address different kinds of evidence.

## Editing without an action bar

Click any existing register row to edit it in place. There are no Preview, Save, Cancel, Split, or Details buttons.

- `Tab` and `Shift+Tab` move through fields in the normal direction.
- `Enter` records the complete active transaction.
- `Escape` restores the value that the currently focused field had when focus entered it. It does **not** discard every edit in the transaction.
- Clicking another row while the active transaction is dirty attempts to save it before opening the chosen row. On success the register remains visible while saving and reloading; on failure the draft stays open.

After selecting a real Transfer account, the selector no longer offers **Select account**. You may change it to a different real account, but you cannot return it to an accountless state. **Select account** remains the initial value for a genuinely new row.

If PostgreSQL rejects the entry, the inline editor remains open with your input intact. Typical causes include a missing date, a zero or malformed amount, a missing account, duplicate accounts in one transaction, or an unbalanced split. Correct the reported problem and press `Enter` again.

## Transaction, posting, and register row

These terms are easy to conflate:

- The **transaction** is the complete event.
- A **posting** is one account assignment within it.
- A displayed **register row** is the transaction as seen through the posting in the open account.

For a two-posting transaction those distinctions can feel academic. They become indispensable for a mortgage payment, payroll run, VAT invoice, or any other [Split Transaction](Split-Transactions).

Next: [Your First Book and Chart of Accounts](Your-First-Book-and-Chart-of-Accounts).
