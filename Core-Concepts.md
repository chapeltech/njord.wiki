# Accounting Fundamentals

Njord maintains accounts and derives financial statements and tax working papers from them. A Book may represent a household, an organisation, or a business covered by an installed jurisdiction pack.

The central object is a **Book**: one self-contained set of accounts and transactions. Each Book has a name, an explicit owner or entity type, and a reporting currency. Books are isolated from one another and have separate access controls.

## Ledger model

Four ideas explain most of Njord:

| Idea | Meaning |
|---|---|
| Account | A named place in which one kind of value is accumulated: a bank account, mortgage, salary, groceries, shareholding, or similar. |
| Transaction | One economic event, with one date and description. |
| Posting | One transaction line assigning part of the event to one account. |
| Report | A dated interpretation of the postings, such as a Balance Sheet or Profit & Loss report. |

A transaction contains at least two postings. For each commodity involved, its postings sum to zero. Paying GBP 86.45 for groceries therefore records both halves of the event:

| Account | Posting |
|---|---:|
| Everyday Current Account | -86.45 GBP |
| Groceries | +86.45 GBP |

Cash decreased and grocery expense increased. This is double-entry bookkeeping; the ordinary two-account editor derives the counter-posting.

**Balanced** means that the postings satisfy this invariant. It does not mean the date, amount, description, or choice of accounts is factually correct. **Reconciled** means that a particular posting has been compared with independent evidence, normally a bank or card statement. A transaction can be balanced but wrong, or balanced and correct but not yet reconciled.

## Account classes and hierarchy

Every normal Book begins with five roots:

- **Assets**: resources controlled by the household or organisation, such as cash, receivables, investments, and property.
- **Liabilities**: obligations, such as a mortgage, credit card, tax payable, or trade creditor.
- **Equity**: the residual interest after liabilities; it also provides the counterpart for opening history and owner funding.
- **Income**: flows earned during a period.
- **Expenses**: resources consumed during a period.

Accounts can be nested. `Expenses → Household → Utilities → Electricity` is still an Expense account; hierarchy adds useful structure without changing its accounting class. Group and root accounts are placeholders: they collect descendant totals but cannot receive postings. Posting accounts open registers and hold entries.

An account is denominated in a commodity. Usually this is a currency, but it may be XAU, XAG, or a security. A particular house is different: its account is normally denominated in money and carries historical cost, while a separate dated valuation can supply a current estimate.

## Application structure

The navigation always includes **Books** and **Help**, while **Admin** appears only to the installation-wide administrator. Opening a Book adds **Accounts**, **Journal**, and **Reports**:

- **Accounts** shows the hierarchy, balances, posting counts, and access to reconciliation. Selecting a posting account opens its register.
- **Journal** shows every posting in conventional debit-and-credit form.
- **Reports** presents the general reports and any reports enabled by a configured jurisdiction pack.
- **Books** lists the available Books. For Book Admins, each card opens that Book's settings and access administration. RO and RW members should open the accounting workspace directly until the current [routing limitation](Current-Limitations-and-Future-Work) is corrected.
- **Help** opens this handbook in a new browser tab.

These destinations and the Book, account, and report cards are ordinary links. Middle-click or Ctrl/Cmd-click uses an ordinary browser tab. The flag menu at the upper right changes display language between English, Panamanian Spanish, and Traditional Chinese; it does not change currencies or accounting facts.

## Financial statements and jurisdiction packs

Every Book has Balance Sheet, Net Worth, Trial Balance, Profit & Loss, and Cash Flow reports. Njord also ships preparation packs for a UK company, a Panama business with an optional residential-property extension, and a Taiwan business with an optional injection-moulding extension.

The packs add identities, periods, mappings, validation, and working papers. Pack activation is explicit; neither a Book name nor its currency selects a jurisdiction. The ledger remains authoritative while each pack supplies a separate reporting interpretation.

Continue with [Recording a Transaction](Your-First-Transaction).
