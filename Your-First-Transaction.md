# Recording a Transaction

Open **A Demo Household**, choose **Accounts**, and select **Household Cash**. The blank row at the foot of the register records new transactions.

Enter the purchase date, a precise description, select **Groceries** as the Transfer account, and enter `42.60` under **Withdrawal**. Leave **Deposit** empty.

![The Household Cash register with a completed new row for a GBP 42.60 grocery purchase](images/new-transaction.png)

*A grocery purchase immediately before it is recorded.*

Press `Enter`. A successful entry folds into a normal register row and the ledger is reloaded from PostgreSQL.

## Resulting postings

The account register presents one account's view of the event. The stored transaction contains two **postings**:

| Account | Amount | Effect |
|---|---:|---|
| Household Cash | -42.60 GBP | Cash asset decreased |
| Groceries | +42.60 GBP | Grocery expense increased |
| **Sum** | **0.00 GBP** | Balanced transaction |

The transaction supplies the common date and description. Each posting supplies an account, an amount, and, where required, a memo.

Njord stores positive postings as debits and negative postings as credits. The register maps those signs to **Deposit** and **Withdrawal** from the open account's perspective. Debit and credit do not mean increase and decrease for every account class; [Account Register and General Journal](Register-and-Journal) defines the conventions.

## Common transaction patterns

Use the amount column appropriate to the account whose register is open:

| Event in a bank register | Transfer account | Register amount | Counter-posting |
|---|---|---:|---:|
| Grocery purchase | Groceries | Withdrawal 42.60 | Groceries +42.60 |
| Salary receipt | Salary | Deposit 3,200.00 | Salary -3,200.00 |
| Transfer to savings | Rainy Day Savings | Withdrawal 500.00 | Savings +500.00 |

A transfer to savings is not an expense: one asset decreases while another increases. A credit-card payment similarly transfers value from a bank asset to a liability; it does not record the card purchases a second time.

## Balance invariant

Every transaction records both the source and destination of value. For each commodity, the signed postings must sum to zero. GBP cannot balance USD, XAU, or a share quantity.

The Transfer editor sends a simple transaction intent. PostgreSQL derives the reciprocal posting and validates the result. Balance proves arithmetic consistency, not factual accuracy: an incorrect date, amount, or account can still form a balanced transaction.

## Inline editing

Select an existing row to edit it in place. Transaction editing has no Preview, Save, Cancel, Split, or Details action bar.

- `Tab` and `Shift+Tab` move between fields.
- `Enter` records the active transaction.
- `Escape` restores the value held by the focused field when it received focus. It does not discard every transaction edit.
- Selecting another row while the current transaction is dirty attempts to record it first.

**Select account** is available only on a new, accountless row. Once a real Transfer account is selected, it may be replaced by another account but not reset to the placeholder.

Validation errors leave the editor open and preserve its contents. Correct the reported field and press `Enter` again. Typical errors are a missing date or account, a zero or malformed amount, a repeated account, or an unbalanced split.

## Transaction, posting, and register row

- A **transaction** is the complete economic event.
- A **posting** assigns part of that event to one account.
- A **register row** presents the transaction through one posting in the open account.

The distinction becomes essential for mortgage payments, payroll, tax invoices, and other [Split Transactions](Split-Transactions).

Continue with [Books and Charts of Accounts](Your-First-Book-and-Chart-of-Accounts).
