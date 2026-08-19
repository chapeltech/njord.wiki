# Register Keyboard Reference

The account register is an inline editor. There is no detached transaction form
and no transaction-local Save, Cancel, Preview, Add split, or Remove button.

| Action | Result |
|---|---|
| Click a transaction row | Selects it and replaces its display cells with inline controls. |
| `Enter` | Records the complete active transaction. On success the register reloads canonical SQL data and folds the editor. |
| `Tab` | Moves to the next field. In an expanded transaction, editing the final blank split materialises it and exposes another blank row; tabbing forward from the final blank split's Withdrawal field records the transaction. |
| `Shift+Tab` | Moves to the previous field. |
| `Escape` | Restores the value that the current field had when it received focus. It does not cancel the whole transaction. |
| Choose `-- Split Transaction --` | Expands simple input so every posting can be edited. Existing split transactions expand when selected. |

## Account selectors

`Select account` appears only for an unassigned new transfer or blank split.
After an account is chosen, the empty choice disappears. The posting can be
moved to another real account but cannot be changed back into an accountless
line through the selector.

## The blank split and balancing suggestion

An expanded transaction always ends with one blank split. If the completed
postings do not balance, Njord shows the exact remainder in muted text in that
row. This is a suggestion, not a saved posting.

- Selecting an account denominated in the suggested commodity promotes the
  amount into a real draft posting.
- Selecting an account in another commodity leaves its amount empty and retains
  the original-commodity remainder for a later row.
- Editing the promoted amount recalculates the remainder in the new final row.
- Once the transaction balances, the final row remains empty and ready for an
  optional additional split.

Partially entered rows without both an account and a non-zero amount are ignored
when recording. A malformed amount is not an empty placeholder and is reported
as an error.

## Saving and errors

Pressing `Enter` sends the complete draft to PostgreSQL. SQL—not the browser—
normalises simple transfers, validates account and commodity rules, and enforces
balance. A rejected write leaves every field open with its input intact. Correct
the reported problem and press `Enter` again.

Moving between untouched rows is entirely local. If a dirty row must be saved,
the register remains visible while the mutation and canonical reload complete;
only the editable controls are temporarily locked.

For the underlying ideas, see [Account Register and General Journal](Register-and-Journal), [Split Transactions](Split-Transactions),
and [Reconciliation](Reconciliation).
