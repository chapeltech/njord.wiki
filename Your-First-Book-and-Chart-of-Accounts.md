# Books and Charts of Accounts

A Book is an independent ledger with its own accounts, transactions, settings, and access control. Create one from **Books → Add book…**.

## Book configuration

| Field | Purpose |
|---|---|
| Identifier | The permanent database handle. Use a short lowercase identifier such as `doodles`; it may contain lowercase letters, digits, `_`, and `-`, and must begin with a letter. |
| Book name | The human-facing name, such as `The Doodles Household`. This can be edited later. |
| Owner or entity | An explicit classification: household, sole trader, partnership, company, charity, trust, or other organisation. |
| Reporting asset | The currency or other asset in which dated reports are presented initially. |

The entity type records the legal or personal owner of the Book. Currency and name do not activate a jurisdiction pack; pack activation requires an explicit profile.

A reporting-currency change is not a bulk conversion of the ledger. Before the first transaction, the initial currency can be replaced cleanly. Once history exists, the Book page records an effective-dated transition. Old accounts and postings keep their commodities; dated reports use the reporting currency in force for their date and require suitable valuation rates.

## The five account classes

A normal Book creates one root for each standard class:

| Class | Ordinary meaning | Usual stored balance |
|---|---|---:|
| Assets (`A`) | Cash, investments, receivables, equipment, property | Positive |
| Liabilities (`L`) | Mortgages, cards, loans, payables, tax due | Negative |
| Equity (`Q`) | Owner funding, opening history, retained results | Negative |
| Income (`I`) | Salary, sales, rent, interest | Negative |
| Expenses (`E`) | Food, utilities, wages, repairs, depreciation | Positive |

The sign column describes the ledger convention, not how statements are printed. Reports present income, expenses, liabilities, and equity in familiar positive-looking sections where appropriate.

An account's **class** says where it belongs in financial statements. Its **kind** says how it is used. A bank account and a fixed asset are both Assets, but their kinds are `bank` and `fixed_asset`. A loan kind must be a Liability; bank, cash, investment, and fixed-asset kinds must be Assets. A plain posting account has no more specialised operational role.

## Account hierarchy

The chart of accounts is a tree. A compact household structure might be:

```text
Assets
  Current Assets
    Current Account
    Savings Account
  Fixed Assets
    12 Acacia Avenue
Liabilities
  Mortgage Loans
    12 Acacia Avenue Mortgage
Income
  Employment
    Salary
Expenses
  Household
    Groceries
    Utilities
      Electricity
      Gas
```

Use group accounts where they make reports or navigation clearer; avoid hierarchy for its own sake. A parent and child must have the same class, cycles are impossible, and sibling names must be distinct. The class selector on the Add account page follows the selected parent because placement determines class.

![The Accounts page showing an indented asset-account hierarchy](images/account-tree.png)

*Posting accounts and placeholder groups in the demonstration chart of accounts.*

Root and group accounts are **placeholders**. They can contain subaccounts and display descendant totals, but cannot receive postings. A non-placeholder account is a posting account and opens a register. An account that already has postings cannot later be turned into a placeholder.

## Account configuration

Choose **Add account…** on the Accounts page, or **Add subaccount** beside the intended parent. Supply:

- a clear leaf name;
- its parent;
- its commodity;
- an account kind;
- whether it is a placeholder; and
- optionally, an opening balance and opening date.

The commodity is what the account counts. A GBP bank account counts GBP. **Gold Bullion** may count XAU, and **Global Equity ETF** may count shares of VWRL. A specific house should normally count money at historical book cost, not one abstract unit of `HOUSE`. Keep its mortgage in a separate Liability account and add dated market estimates as account valuations.

The **Pretax fraction** defaults to `1`. Change it only when a defined reporting policy requires another factor. Jurisdiction-specific tax mappings remain separate from the account tree.

Bank and cash kinds are automatically included among the Book's cash accounts for Cash Flow reporting. Choose kinds accurately: they are semantic data, not decoration.

## Account granularity

Each account should answer a defined reporting question. `Utilities` may be sufficient for a small household; separate Electricity, Gas, Water, and Broadband accounts are justified when their individual history informs decisions. A single `General Expenses` account discards classification that cannot be reconstructed reliably.

Prefer stable meanings. Rename a leaf for clarity if needed, but do not reuse an old account for a different economic purpose. The account's internal identity remains stable when its visible leaf name or parent changes, so reorganisation need not rewrite its transactions.

Before entering ordinary activity, decide how much earlier history to bring forward. [Opening Balances and Cutover](Starting-from-Today) defines the procedure.
