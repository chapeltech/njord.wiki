# Your First Book and Chart of Accounts

A Book is an independent ledger, not a folder or a filter over shared tables. Create one from **Books → Add book…**. The form asks for four decisions.

## Book identity

| Field | Purpose |
|---|---|
| Book ID | The permanent database handle. Use a short lowercase identifier such as `doodles`; it may contain lowercase letters, digits, `_`, and `-`, and must begin with a letter. |
| Name | The human-facing name, such as `The Doodles Household`. This can be edited later. |
| Owner/entity | An explicit classification: household, sole trader, partnership, company, charity, trust, or other organisation. |
| Reporting currency | The currency in which dated reports are presented initially. |

Choose the entity type because it is true, not because you want a particular report to appear. Njord never infers a UK company from a GBP currency, a Panama company from PAB, or a jurisdiction from the Book's name. A business pack becomes active only after its explicit profile has been completed.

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

## Design the hierarchy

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

Root and group accounts are **placeholders**. They can contain subaccounts and display descendant totals, but cannot receive postings. A non-placeholder account is a posting account and opens a register. An account that already has postings cannot later be turned into a placeholder.

## Adding an account

Choose **Add account…** on the Accounts page, or **Add subaccount** beside the intended parent. Supply:

- a clear leaf name;
- its parent;
- its commodity;
- an account kind;
- whether it is a placeholder; and
- optionally, an opening balance and opening date.

The commodity is what the account counts. A GBP bank account counts GBP. **Gold Bullion** may count XAU, and **Global Equity ETF** may count shares of VWRL. A specific house should normally count money at historical book cost, not one abstract unit of `HOUSE`. Keep its mortgage in a separate Liability account and add dated market estimates as account valuations.

The **Pretax fraction** defaults to `1`. It is a generic reporting factor used by Njord's pre-tax/post-tax presentation; leave it at `1` unless you have deliberately chosen a different treatment. Jurisdiction-specific tax mapping is separate from the account tree and should be configured through the relevant pack rather than encoded into an account name.

Bank and cash kinds are automatically included among the Book's cash accounts for Cash Flow reporting. Choose kinds accurately: they are semantic data, not decoration.

## Choose useful granularity

An account should answer a question worth asking. `Utilities` alone may be sufficient for a small household; separate Electricity, Gas, Water, and Broadband accounts are useful only if their individual history informs decisions. Conversely, putting every payment into `General Expenses` throws away information that cannot be reconstructed reliably later.

Prefer stable meanings. Rename a leaf for clarity if needed, but do not reuse an old account for a different economic purpose. The account's internal identity remains stable when its visible leaf name or parent changes, so reorganisation need not rewrite its transactions.

Before entering ordinary activity, decide how much earlier history to bring forward. [Starting from Today](Starting-from-Today) describes the cut-over.
