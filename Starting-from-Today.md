# Opening Balances and Cutover

Choose a **cutover date**, record the financial position at that date, and enter subsequent activity. Earlier transaction-level history is optional.

For a 1 September cutover, obtain bank and card statements, mortgage statements, investment holdings, outstanding invoices, and reliable asset records at the close of 31 August. Opening figures must describe one coherent instant.

## Opening-balance accounting

When a posting account is added with a non-zero opening balance and date, Njord creates a balanced transaction against an Equity account named **Opening Balance**. It does not treat pre-Njord wealth as current-period income.

For a current account containing GBP 8,400:

| Account | Posting |
|---|---:|
| Current Account | +8,400 GBP |
| Opening Balance | -8,400 GBP |

For a credit-card debt of GBP 620:

| Account | Posting |
|---|---:|
| Credit Card | -620 GBP |
| Opening Balance | +620 GBP |

Taken together, the Opening Balance equity postings represent the net position that arose before Njord's detailed history begins. They are not a suspense account to be left unexplained indefinitely, nor revenue earned on the cut-over date.

Use the ledger's ordinary sign convention when entering opening balances:

- assets and expenses are normally positive;
- liabilities, equity, and income are normally negative;
- zero needs no opening transaction; and
- a placeholder cannot have an opening balance.

An opening date is required with a non-zero balance. Use one consistent policy—for example, statement balances at the end of 31 August entered as the opening state for the 1 September cut-over—and document it.

## Cutover procedure

1. Create the Book with the correct entity type and initial reporting currency.
2. Build the account hierarchy before entering routine activity.
3. Add liquid assets: bank, cash, and savings accounts.
4. Add liabilities: cards, loans, mortgages, trade creditors, and tax balances.
5. Add investments and other material assets in the commodity each account genuinely counts.
6. Enter outstanding receivables and payables with enough supporting detail for their later settlement.
7. Compare the resulting Balance Sheet and Trial Balance with your source schedule.
8. Begin recording normal transactions from the cut-over onward.

The Add account form can create an opening balance for a straightforward account. More elaborate opening history—several accounts in one event, invoice-level metadata, or a mixed funding transaction—is better entered as deliberate balanced transactions rather than as unrelated opening lines.

## Investments and commodities

For a fungible holding, the account balance is a quantity. If you own 120 units of VWRL, the investment account may be denominated in `VWRL` and opened with `+120`; Njord creates an `Opening Balance (VWRL)` equity counterpart of `-120`. A dated VWRL-to-reporting-currency rate supplies market value for Net Worth without rewriting the 120-unit ledger balance.

The same method applies to XAU and XAG. Different commodities do not cancel one another: each must balance within its own unit. This is why Njord may create a separate opening-equity account for each commodity.

## Houses and other unique assets

A particular house is normally a money-denominated fixed-asset account carrying book cost, not a quantity of one `HOUSE`. Keep the associated mortgage as a separate liability. For example:

| Opening item | Account | GBP posting |
|---|---|---:|
| House at historical cost | 12 Acacia Avenue | +325,000 |
| Mortgage outstanding | 12 Acacia Avenue Mortgage | -248,000 |

Njord can hold dated account valuations separately, such as an estate-agent estimate of GBP 425,000. The Balance Sheet continues to report the ledger basis; Net Worth can use the current valuation. Preserving both figures avoids silently turning an estimate into an accounting transaction.

## Cutover errors

- **Duplicate history:** an opening bank balance that includes August activity must not be combined with the same August transactions.
- **Artificial balancing:** investigate omitted accounts and inconsistent dates instead of creating unexplained income or expense.
- **Netting:** record a house and mortgage, or a bank balance and overdraft, under their distinct economic identities.
- **Market estimates:** store estimates as valuations rather than historical cost.
- **Lost invoice identity:** preserve debtor, creditor, due-date, and allocation detail where settlement must later be tracked.
- **Unverified balances:** generated opening entries balance arithmetically; their source figures still require review.

Every new posting begins unreconciled. Once the opening schedule has been checked against independent evidence, use the reconciliation workspace deliberately. The generated Opening Balance equity postings have no bank statement of their own, but they should still be reviewed as the counterparts of the verified opening schedule.

Continue with the [Account Register and General Journal](Register-and-Journal).
