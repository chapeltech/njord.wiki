# Reconciliation

To **reconcile** a posting is to assert that it agrees with independent evidence. For a bank account, that evidence is usually a statement issued by the bank. For a card it is the card statement; for a loan it may be a lender's schedule or statement.

Reconciliation is not another form of balancing:

| Property | What it establishes |
|---|---|
| Balanced | The transaction's signed postings sum to zero in every commodity. |
| Correct | The recorded date, amount, description, accounts, and economic interpretation match reality. |
| Reconciled | A particular posting has been compared with an independent record and marked as agreeing. |

PostgreSQL guarantees balance. A person judges correctness and marks reconciliation. A fabricated GBP 100 purchase can be perfectly balanced; choosing the wrong expense account does not disturb the arithmetic; reconciling the bank half does not prove its tax treatment.

## Reconciliation belongs to postings

Njord reconciles a posting, not an entire transaction. Consider a split mortgage payment:

| Posting | Possible evidence |
|---|---|
| Bank withdrawal | Bank statement |
| Mortgage principal reduction | Lender statement |
| Interest expense | Lender's interest breakdown |

The bank posting can agree with the bank statement before the principal/interest allocation has been checked. Marking the whole transaction with one flag would erase that distinction.

Every newly inserted posting begins unreconciled, including postings inserted through direct SQL. A database trigger creates the marker; this is not a browser convention that another client can bypass.

## Using the workspace

Open a Book and choose **Accounts → Reconcile**. You can also follow an individual account's unreconciled count to open the page with that account selected.

The page shows Date, Description, Account, Asset, Deposit, Withdrawal, and a **Reconciled** checkbox. Use the account filter to select the bank, card, loan, or other account represented by your evidence. The summary states how many displayed postings remain unreconciled.

A disciplined statement review is:

1. Obtain the statement from the institution rather than relying on a notification or memory.
2. Select the corresponding Njord account.
3. Work through statement entries, comparing date, amount, and recognizable description.
4. For each genuine match, tick **Reconciled**.
5. Investigate missing, duplicated, or differing entries instead of marking them merely to reduce the count.
6. Review any remaining open postings as timing differences, omissions, or errors.

The current workspace is intentionally a posting checklist. It does not yet ask for a statement end date and closing balance, calculate a statement difference, or preserve a named reconciliation session. Those features must not be assumed from the presence of checkboxes. The user remains responsible for proving that the reviewed set agrees with the source statement.

## Where status appears

The account register has no `R` column and no reconciliation controls. That separation keeps routine inline entry uncluttered.

The Accounts page reports unreconciled counts for accounts and groups. The General Journal shows a compact `R` on a reconciled posting. The reconciliation workspace is the only browser page that changes the state.

Njord has no separate “cleared” stage and no “resolved transaction” state. A posting is either marked unreconciled or reconciled. If an organisation needs a distinction between bank-pending, cleared, and formally reconciled, that is a future workflow rather than a hidden interpretation of the current checkbox.

## What edits do

Reconciliation is preserved or reopened according to the fact changed:

- changing a posting's account or amount makes that posting unreconciled again;
- changing only the transaction date or description preserves its state;
- changing only a posting memo preserves its state; and
- replacing a transaction preserves reconciliation for a posting whose account-and-amount pair is unchanged.

The reason is that account and amount form the logical quantitative identity used by the replacement path. If a date correction invalidates your evidential comparison, untick the posting manually before reviewing it again; the database does not infer that policy.

Deleting a posting deletes its reconciliation state. A newly introduced replacement posting starts unreconciled. These rules apply in SQL and through the Web UI.

## The sparse SQL representation

Internally, `unreconciled_postings` stores only open markers keyed by Book, transaction, and account. Presence means unreconciled; absence means reconciled. This inversion keeps the table sparse as work is completed and lets the posting's foreign key remove obsolete markers automatically.

The checkbox presents the positive human statement—checked means reconciled—so direct SQL users should remember that deleting the marker is what performs that transition. Use the supported mutation where practical rather than manipulating markers by hand.

Reconciliation is the last line of defence against omissions and duplications, but not against every classification error. After reconciling source accounts, review the relevant reports and supporting schedules as a separate period-end task.
