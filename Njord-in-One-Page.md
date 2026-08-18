# Njord in One Page

Njord is a self-hosted system for keeping accounts and deriving financial and tax working papers from them. It is suitable for a household ledger, an organisation's books, or a small business whose jurisdiction is covered by an installed pack. It is not a bank feed, a tax adviser, or an electronic filing service.

The central object is a **Book**: one self-contained set of accounts and transactions. Each Book has a name, an explicit owner or entity type, and a reporting currency. In the appliance, each Book is also a separate PostgreSQL database. That gives backup, access control, and direct SQL work a genuine ledger boundary.

## The model

Four ideas explain most of Njord:

| Idea | Meaning |
|---|---|
| Account | A named place in which one kind of value is accumulated: a bank account, mortgage, salary, groceries, shareholding, or similar. |
| Transaction | One economic event, with one date and description. |
| Posting | One transaction line assigning part of the event to one account. |
| Report | A dated SQL interpretation of the postings, such as a Balance Sheet or Profit & Loss report. |

A transaction contains at least two postings. For each commodity involved, its postings sum to zero. Paying GBP 86.45 for groceries therefore records both halves of the event:

| Account | Posting |
|---|---:|
| Everyday Current Account | -86.45 GBP |
| Groceries | +86.45 GBP |

Nothing disappeared from the model: cash decreased and grocery expense increased. This is double-entry bookkeeping without requiring the user to type a separate counter-entry for an ordinary two-account transaction.

**Balanced** means that the postings satisfy this invariant. It does not mean the date, amount, description, or choice of accounts is factually correct. **Reconciled** means that a particular posting has been compared with independent evidence, normally a bank or card statement. A transaction can be balanced but wrong, or balanced and correct but not yet reconciled.

## The account tree

Every normal Book begins with five roots:

- **Assets**: resources controlled by the household or organisation, such as cash, receivables, investments, and property.
- **Liabilities**: obligations, such as a mortgage, credit card, tax payable, or trade creditor.
- **Equity**: the residual interest after liabilities; it also provides the counterpart for opening history and owner funding.
- **Income**: flows earned during a period.
- **Expenses**: resources consumed during a period.

Accounts can be nested. `Expenses → Household → Utilities → Electricity` is still an Expense account; hierarchy adds useful structure without changing its accounting class. Group and root accounts are placeholders: they collect descendant totals but cannot receive postings. Posting accounts open registers and hold entries.

An account is denominated in a commodity. Usually this is a currency, but it may be XAU, XAG, or a security. A particular house is different: its account is normally denominated in money and carries historical cost, while a separate dated valuation can supply a current estimate.

## The interface

The unscoped workspace has **Books**, and **Admin** appears only to the installation-wide administrator. Opening a Book adds **Accounts**, **Journal**, and **Reports**:

- **Accounts** shows the hierarchy, balances, posting counts, and access to reconciliation. Selecting a posting account opens its register.
- **Journal** shows every posting in conventional debit-and-credit form.
- **Reports** presents the general reports and any reports enabled by a configured jurisdiction pack.
- **Books** lists the available Books; each card opens that Book's settings and access administration. It is not a Book-selection dropdown.

These destinations and the Book, account, and report cards are ordinary links. Middle-click or Ctrl/Cmd-click uses an ordinary browser tab. The flag menu at the upper right changes display language between English, Panamanian Spanish, and Traditional Chinese; it does not change currencies or accounting facts.

## Reports and tax packs

Every Book has Balance Sheet, Net Worth, Trial Balance, Profit & Loss, and Cash Flow reports. Njord also ships preparation packs for a UK company, a Panama business with an optional residential-property extension, and a Taiwan business with an optional injection-moulding extension.

The packs add explicit identities, periods, mappings, checks, and working papers. They do not infer a jurisdiction from the Book's name or currency, and they do not turn draft figures into filed returns. Tax classifications can be subtler than the account tree, so the ledger remains authoritative while a pack supplies a separate reporting interpretation.

## Why SQL matters

PostgreSQL owns the accounting rules, validation, authorisation, labels, translations, and report definitions. PostgREST exposes that SQL API. Elm renders the page structures returned by the database and provides pleasant inline editing; it is not a second accounting engine. The same rules therefore apply to the Web UI, imports, and direct SQL access.

Continue with [Touring the Demo Books](Touring-the-Demo-Books) or go directly to [Your First Transaction](Your-First-Transaction).
