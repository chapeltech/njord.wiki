# Split Transactions

A simple transaction moves one amount between two accounts. A **split transaction** assigns one event to three or more accounts. “Double entry” means that every event has balanced postings; it does not mean that every event has exactly two lines.

The standard household example is a GBP 1,200 mortgage payment:

| Account | Deposit | Withdrawal | Meaning |
|---|---:|---:|---|
| Everyday Current Account | | 1,200 | Cash paid. |
| 12 Acacia Avenue Mortgage | 800 | | Liability reduced by principal. |
| Mortgage Interest | 400 | | Interest expense incurred. |
| **Total signed postings** | | **0** | `-1,200 + 800 + 400 = 0` |

If the whole GBP 1,200 were transferred to the mortgage liability, the transaction would still balance, but the accounts would be wrong: interest would be mistaken for principal and the outstanding debt would fall too quickly.

## Expanding an existing split

Open **A Demo Household → Accounts → Everyday Current Account**, then click a **Mortgage payment**. The summary row becomes editable and all of its postings appear below it, including the current-account posting. Each detail line has Memo, Account, Deposit, and Withdrawal fields.

The last detail line is always blank. It is an entry surface, not a saved posting. As soon as you edit it, that line becomes part of the draft and another blank line appears. There is no **Add split** or **Remove** button.

Incomplete lines without both a real account and a non-zero amount are omitted from the mutation candidate. They are treated as unfinished register state, not as zero-valued postings. A malformed non-empty amount such as `12..3` is different: it remains an error rather than being silently discarded.

## Turning a simple transaction into a split

In a new or existing simple row, open **Transfer** and select `-- Split Transaction --`. Njord expands the transaction in place. The account whose register is open is already one posting; use the detail rows to describe the counterpart postings.

For the mortgage example:

1. Enter the date and `Mortgage payment` as the transaction description.
2. Enter a Withdrawal of `1200` in the parent register row.
3. Choose `-- Split Transaction --` in Transfer.
4. In a split row, choose `12 Acacia Avenue Mortgage`, optionally enter memo `Principal`, and enter a Deposit of `800`.
5. Move out of the value field. The final blank row shows the remaining `400` as a muted balancing suggestion.
6. Choose `Mortgage Interest` in that suggested row. Because it uses the same GBP commodity, the suggestion becomes the line's amount and a new blank row appears.
7. Press `Enter` to record the complete transaction.

The balancing amount comes from PostgreSQL's draft-balance function. Elm merely displays it. Until an account is selected, the suggestion has no account and is not a posting. Selecting an account in the suggested commodity promotes it into a real draft line. Selecting an account denominated in another commodity does not pretend that the quantities are interchangeable; its amount remains empty.

You can override a promoted amount. If, for example, the principal was actually GBP 790, change it and the final row will suggest the new GBP 410 remainder after the draft balance is refreshed.

## Balancing rules

Njord validates the complete intent when `Enter` is pressed:

- a transaction has at least two complete postings;
- every posting has a real non-placeholder account and a numeric non-zero amount;
- an account appears at most once in one transaction; and
- signed amounts sum to zero separately for every commodity.

The one-line-per-account rule keeps a posting's accounting identity unambiguous. If two portions belong to the same account, combine their amount and use the posting memo or transaction description to preserve the useful explanation.

If a draft remains unbalanced, Njord does not create an `Imbalance-GBP` account or silently save a plug. PostgreSQL rejects it and the expanded editor stays open. Correct the postings and press `Enter` again.

## Multiple commodities

A valuation rate is not itself permission to cancel unlike units. Five XAU and GBP 10,000 do not sum meaningfully. A transaction involving more than one commodity must balance each commodity independently, often with explicit trading or basis accounts appropriate to the ledger's design. The simple Transfer editor is intentionally limited to accounts using the same commodity.

Market valuations are separate dated facts used by reports. They do not manufacture balancing currency postings and do not rewrite the quantities held.

## Keyboard and cancellation

Split editing follows the same register contract as simple editing:

- `Tab` and `Shift+Tab` traverse the inline fields; forward `Tab` from the final blank split's Withdrawal field records the transaction;
- `Enter` records the whole transaction;
- `Escape` restores only the active field; and
- selecting another row while the draft is dirty attempts one save before moving.

There is no transaction-wide Cancel button. If `Enter` is rejected, the values remain visible for correction. This keeps ordinary entry close to GnuCash's register style while retaining Njord's strict SQL validation.

Next: [Reconciliation](Reconciliation).
