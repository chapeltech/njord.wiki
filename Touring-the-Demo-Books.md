# Touring the Demo Books

An appliance started with `NJORD_INSTALL_EXAMPLES=1` contains five illustrative Books. They are deliberately rich enough to explore reports and workflows without entering data first. Their people, identifiers, values, and deadlines are fictional.

| Book | What it demonstrates |
|---|---|
| **A Demo Household** | Bank and cash accounts, a house and mortgage, shares and metals, ordinary income and spending, split mortgage payments, valuation, and reconciliation. |
| **Personal** | A nearly empty household Book with the standard account roots and uncategorised accounts. It is useful for trying data entry from a small base. |
| **Acacia Digital Ltd** | A GBP UK limited company with invoices, VAT, fixed assets, Corporation Tax mappings, and statutory-account working papers. |
| **Bahia Verde Rentals, S.A.** | A PAB Panama company with rental property, tenants, deposits, repairs, improvements, tax and ITBMS working papers. |
| **福爾摩沙精密塑膠有限公司** | A TWD Taiwan injection-moulding company with inventory, uniform invoices, production runs, machines, moulds, business tax, and income-tax working papers. |

Start with **A Demo Household**. Its data will recur throughout the introductory chapters.

## Books and browser tabs

The first page is **Books**. A whole Book card is a link: click it to open the Book-management page, or middle-click/Ctrl-click/Cmd-click to open it in another browser tab. This is intentional; Njord uses browser tabs rather than inventing application tabs.

The Book page identifies the entity, reporting currency, currency history, configuration, lifecycle state, and—when authorised—Book access. Jurisdiction forms appear only where their pack is technically applicable. A displayed pack is not necessarily enabled: a household does not become a company merely because it uses GBP, PAB, or TWD.

Once a Book is open, the navigation row adds **Accounts**, **Journal**, and **Reports**. The active Book's name and current reporting currency appear as context in the header. Use **Books** to leave that context; there is no Book dropdown.

## Accounts: read the tree first

Choose **Accounts** in A Demo Household. Expand and collapse the disclosure arrows. The indentation is meaningful:

```text
Assets
  Current Assets
    Everyday Current Account
    Household Cash
    Rainy Day Savings
  Fixed Assets
    12 Acacia Avenue
  Investments
    Gold Bullion
    Silver Bullion
    Global Equity ETF
```

Root and group rows are placeholders. They show descendant information but do not open registers. A named posting account is a link; open **Everyday Current Account**.

The Accounts table distinguishes several quantities:

- **Native balance** is measured in the account's own commodity.
- **Reporting market value** uses the latest applicable commodity rate or account valuation when one exists.
- **Postings** counts ledger lines below that point in the tree.
- **Unreconciled** counts postings still awaiting comparison with evidence.

Gold Bullion therefore carries a quantity in XAU, while 12 Acacia Avenue carries a GBP book value and can have a separate GBP market estimate. A missing valuation is shown as unavailable rather than guessed.

## The account register

The register is the account-centred view familiar from cheque-book software. Its columns are **Date, Description, Transfer, Deposit, Withdrawal, Balance**. Each displayed row is the posting belonging to the open account; **Transfer** names the other account for a simple transaction or identifies a split transaction.

Click February's **Weekly groceries** row. It becomes editable in place. There is no Actions column and no detached transaction form. Press `Escape` to restore only the currently focused field. Do not press `Enter` unless you intend to record the edited transaction: `Enter` is Save in the register.

Select the March **Mortgage payment**. It expands to show all three postings: the current-account withdrawal, reduction of the mortgage liability, and mortgage-interest expense. The blank final split row is part of the editor, not a stored posting.

The permanent row at the bottom is where new transactions are entered. The next chapters use it in detail.

## Journal and reconciliation

Choose **Journal**. The General Journal displays every transaction as its constituent postings. Date and description appear once per transaction; account, memo, debit, credit, and the compact `R` reconciliation indicator belong to each posting. This is the clearest view when you want to inspect the complete double entry rather than one account's perspective.

Return to **Accounts** and choose **Reconcile**, either for the whole Book or through an individual account's unreconciled count. The reconciliation page is a posting checklist with an optional account filter. Older household entries have already been marked reconciled; recent ones remain open so the workflow is visible.

The account register itself deliberately has no reconciliation column. Daily entry and evidence matching are separate workspaces.

## Reports

Choose **Reports**. The general report cards are grouped in a library. The whole card is a link, so middle-click works here too. Try these in separate tabs:

- **Balance Sheet**: book-value assets, liabilities, and equity at a date.
- **Net Worth**: dated market valuation where available, plus a bar chart over time.
- **Profit & Loss**: income and expenses over a period.
- **Trial Balance**: every account in debit-and-credit form.
- **Cash Flow**: movement in accounts marked as cash or cash equivalents.

Each report page owns its relevant date or date-range controls. Refreshing the report asks PostgreSQL to derive the result again; the browser does not calculate it.

The company demonstrations add their own report groups. Treat those outputs as preparation working papers. They are useful for understanding how ledger accounts map into jurisdiction-specific views, but they are not official forms and should not be filed without review.

## Language

The upper-right button is a flag. It offers flags only: 🇬🇧 for `en-GB`, 🇵🇦 for `es-PA`, and 🇹🇼 for `zh-TW`. The choice is stored in this browser and shared with its other tabs. It changes the interface vocabulary supplied by SQL; account names and other stored business facts remain as entered.

Next: [Your First Transaction](Your-First-Transaction).
