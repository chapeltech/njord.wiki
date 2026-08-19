# Glossary

Terms are defined as Njord uses them. Some authorities and accounting systems
use narrower or broader definitions, particularly for tax classifications.

- **Account** — A named place in the ledger where postings of one economic
  character accumulate. Bank accounts are accounts, but so are Sales, Rent,
  VAT Control, Share Capital, and Depreciation.
- **Account class** — One of assets, liabilities, equity, income, or expenses.
  The class determines where an account appears in the financial statements;
  it does not identify its parent in the account tree.
- **Account kind** — Additional operational meaning attached to an account,
  such as bank, cash, fixed asset, investment, or loan. Reports use explicit
  kinds rather than guessing from names.
- **Account mapping** — An explicit association between a ledger account and a
  statutory, tax, or management-reporting category in a jurisdiction pack.
- **Account valuation** — A dated estimate for one particular account, useful
  when the account represents an indivisible asset such as a house.
- **Accounts payable** — Amounts owed to suppliers for purchases already
  recognised. Commonly called trade creditors.
- **Accounts receivable** — Amounts owed by customers for sales already
  recognised. Commonly called trade debtors.
- **Accrual accounting** — Recognition of economic activity when it is earned
  or incurred rather than only when cash moves.
- **Ageing** — Grouping unpaid invoices by how long they have been outstanding
  or overdue.
- **Allocation** — A recorded link between an invoice and a payment or credit
  that settles some or all of it.
- **Asset** — A resource controlled by the Book's entity: cash, receivables,
  inventory, investments, equipment, or property.
- **Balanced transaction** — A transaction whose postings sum to zero in every
  asset or commodity involved. Balanced is a structural property, not evidence
  that the transaction is factually correct.
- **Balance Sheet** — A statement of assets, liabilities, and equity at one
  date, based on ledger carrying amounts and the selected reporting currency.
- **Book** — One independent set of accounts and records. Njord stores each
  Book in its own PostgreSQL database while a control database holds the global
  catalogue and access grants.
- **Book value** — The amount carried in the ledger after recognised additions,
  disposals, depreciation, and other postings. It need not equal a current
  market estimate.
- **Capital expenditure** — Spending that creates or improves a long-lived
  asset rather than being consumed as an ordinary period expense.
- **Cash Flow report** — A period report explaining movements in cash accounts
  by activity. Cash flow and profit differ whenever recognition and payment
  occur at different times or cash buys and sells balance-sheet items.
- **Chart of accounts** — The complete hierarchy of accounts in a Book.
- **Commodity** — The fungible unit in which an account or posting is
  denominated, such as GBP, USD, AAPL shares, or XAU. A unique property is
  instead represented by its own fixed-asset account and dated account
  valuations.
- **Control account** — A ledger account used to accumulate and reconcile a
  process such as VAT, receivables, payables, or a bank balance.
- **Credit** — One side of double-entry notation. Credits ordinarily increase
  liabilities, equity, and income and decrease assets and expenses. The word
  does not mean “good”, “income”, or “money received”.
- **Debit** — The other side of double-entry notation. Debits ordinarily
  increase assets and expenses and decrease liabilities, equity, and income.
- **Depreciation** — Systematic recognition of the consumption of a long-lived
  asset's book value. It is distinct from a new market valuation and may be
  treated differently for tax.
- **Direct SQL access** — Use of PostgreSQL tools against Njord's databases
  under a named database role. The same constraints and grants remain
  authoritative outside the web interface, although the packaged appliance
  currently exposes no end-user network SQL service.
- **Double entry** — The system in which every transaction is represented by a
  balanced set of postings. It means at least two effects, not necessarily two
  rows: a split transaction may contain many.
- **Effective-dated value** — A setting or rate that applies from a stated date
  until superseded, allowing historical reports to use the value that applied
  at the time.
- **Equity** — The residual interest after liabilities are deducted from
  assets. Contributions, retained results, and distributions explain its
  movement; it is not itself a pile of cash.
- **Expense** — Consumption of resources in earning income or operating the
  entity during a period. Tax deductibility is a separate classification.
- **General Journal** — A chronological view across all accounts, as opposed to
  a register viewed from one selected account.
- **Income** — Value earned during a period. It may be recognised before or
  after the associated cash receipt.
- **Indirect tax** — Tax charged through transactions, such as UK VAT, Panama
  ITBMS, or Taiwan business tax. Njord records explicit transaction treatment
  and control-account effects; it does not infer them from prose.
- **Invoice** — A dated claim for payment from a customer or supplier. An
  invoice can exist before it is paid and can be settled by several allocations.
- **Journal** — See **General Journal**.
- **Jurisdiction pack** — SQL-owned schema, configuration, classifications,
  validations, and reports for a defined accounting or tax-preparation scope.
- **Liability** — A present obligation, such as a loan, credit-card balance,
  unpaid supplier invoice, tenant deposit, or tax payable.
- **Market estimate** — A dated estimate of current value. Njord keeps estimates
  distinguishable from ledger postings so a change in estimated value does not
  silently rewrite historical accounting.
- **Native amount** — An amount expressed in the commodity of its account or
  posting before conversion to the Book's reporting currency.
- **Net Worth** — Current valued assets less liabilities at a chosen date. Its
  use of market estimates is why it can differ legitimately from equity on the
  Balance Sheet.
- **Pack profile** — The Book-specific record that activates and configures a
  jurisdiction pack. Currency alone never activates one.
- **Placeholder account** — A node used to organise subaccounts but not to
  receive postings itself.
- **Posting** — One account-specific line of a transaction. Reconciliation and
  account balances attach to postings, while the date and principal description
  belong to their transaction.
- **Profit & Loss report** — Income, expenses, and resulting profit or loss over
  a period. It measures activity, unlike the point-in-time Balance Sheet.
- **Reconciliation** — Matching ledger postings to an independent record such
  as a bank statement. A reconciled posting has been checked against that
  evidence; reconciliation does not prove the underlying purchase was proper.
- **Register** — The transaction view from one account's perspective, showing
  deposits, withdrawals, transfers, and the running balance.
- **Reporting currency** — The currency in which a Book presents converted
  reports. Changes are effective-dated so they do not alter the meaning of
  earlier periods.
- **RO / RW / Admin** — Per-Book access levels: read-only, read-write, and Book
  administration. Global administration is a separate installation-wide
  capability.
- **Split transaction** — A transaction with more than two postings, such as a
  mortgage payment divided among cash, principal, interest, and fees.
- **Taxable profit** — The result after applying the relevant tax
  classifications and adjustments to accounting profit. It is not simply the
  Profit & Loss total under another name.
- **Transaction** — One dated economic event with a description and a balanced
  collection of postings.
- **Trial Balance** — A list of debit and credit balances by account, used to
  inspect the ledger's classification and arithmetic structure.
- **Valuation rate** — An effective-dated conversion rate from one commodity to
  another, used for reporting without changing the native quantity.
- **Valuation observation** — Append-only evidence obtained from a provider,
  including its raw quote fields, basis, timestamps, provenance, and model
  metadata. SQL validates an observation before deriving a canonical value.
- **Valuation source** — A Book configuration that maps an asset or fixed-asset
  account to a named provider, instrument, quote basis, price field, and refresh
  interval.
- **Valuation synchronisation** — Explicit acquisition and atomic recording of
  due valuation observations. Acquisition is external; value selection,
  scaling, conversion, and report treatment remain SQL policy.
- **Working paper** — A reviewable preparation schedule supporting accounts or
  a return. A working paper is not a filed document, submission instruction,
  acknowledgement, or professional opinion.

For examples rather than definitions, see [Transaction Patterns](Transaction-Pattern-Cookbook)
and the [Report Reference](Report-Matrix).
