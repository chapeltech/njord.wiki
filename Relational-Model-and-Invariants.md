# Database Model and Invariants

Njord's core ledger is small: a Book has accounts; a transaction has postings; each posting affects one account by an exact signed amount. Most of the surrounding schema either protects those relationships or attaches additional facts without duplicating the ledger amount.

The historical internal names remain visible in the base schema:

| Accounting term | Base table | Clean Book-local view |
| --- | --- | --- |
| Book settings | `books` | `book_settings` |
| Account | `accts` | `accounts` |
| Transaction header | `xactions` | `transactions` |
| Posting or transaction line | `xaction_bits` | `postings` |

The views omit the invariant `book_id` where the selected database already identifies the Book. The base tables retain it so composite foreign keys can prove that related rows belong to the same ledger.

## The Book singleton

A Book database must contain exactly one row in `books`, and its `id` must equal the database name. The row holds the editable display name, current reporting-currency cache, explicit entity type, and optional archive timestamp. A trigger prevents changing the handle to anything other than `current_database()`; another prevents deleting the row instead of deleting the database.

Reporting currency has an effective-dated source in `book_reporting_currencies`. The value on `books` is only the current-date cache. Deferred triggers require the cache and history to agree and reject future-dated transitions, because a future row could otherwise become current without a statement to refresh the cache. Reports resolve the denomination applicable to their report date; changing currency does not rewrite accounts or postings.

Entity type is explicit. A USD Book is not thereby Panamanian, and a GBP Book is not thereby a UK company. Jurisdiction profiles are also explicit, limited to compatible business entity types and reporting currencies, and mutually exclusive at the base-profile level.

## Assets and exact values

`asset` contains units of account: currencies, metals, securities, and similar commodities. Accounts carry an `atype`, so a bank account might be denominated in GBP while a holding account is denominated in XAU or shares. Numeric amounts use exact PostgreSQL `NUMERIC`, never binary floating point; posting amounts must be finite and non-zero.

`valuations` stores dated unit rates from one asset to another. A zero rate is accepted only when immutable evidence identifies a worthless non-currency instrument; zero currency-conversion rates remain invalid. Each source, destination, and timestamp has at most one canonical rate. `account_valuations` is different: it stores the total observed value of one specific fixed-asset account, such as a particular house. Such a house is not modelled as one fungible unit of a fabricated “HOUSE” commodity.

An account valuation may refer only to a non-placeholder Asset account whose kind is `fixed_asset`. A commodity valuation does not alter ledger quantity, and an account valuation does not post a revaluation transaction. Net Worth may use them; ordinary book-value statements continue to use postings.

`asset_valuation_sources` and `account_valuation_sources` define how external evidence maps to those canonical values. `valuation_observations` is the append-only evidence log: provider, timestamps, quote basis, raw fields, provenance, and model metadata. Typed SQL functions validate observations against the active source mapping before updating `valuations` or `account_valuations`. The acquisition program transports evidence; SQL retains selection, scaling, conversion, and report policy.

## Accounts: class, kind, and hierarchy

Account class answers where an account belongs in the accounting equation. The stored codes are:

| Code | Class |
| --- | --- |
| `A` | Asset |
| `L` | Liability |
| `E` | Expense |
| `I` | Income |
| `Q` | Equity |

Account kind answers how the node is used. Current kinds include `root`, `group`, `posting`, `bank`, `cash`, `fixed_asset`, `investment`, `loan`, and `director_loan`. Kind and class are orthogonal except where the kind has a required class: for example, `bank`, `cash`, `fixed_asset`, and `investment` require Asset, while `loan` and `director_loan` require Liability.

The hierarchy is an adjacency list through `(book_id, parent_id)`. SQL enforces all of the following:

- every account references the Book, a known class, a known asset, and a known kind;
- each class has at most one root in a Book;
- a root has no parent, has kind `root`, and is a placeholder;
- every non-root has a parent and cannot have kind `root`;
- a `group` is a placeholder;
- parent and child have the same class;
- an account cannot parent itself or create a longer cycle;
- a blank display name is normalised to the stable account id, sibling names are unique, and names cannot contain `:` because colon is the display-path separator;
- the pre-tax factor is finite and non-negative, while default business use lies between zero and one; and
- an account with postings cannot become a placeholder.

Placeholder accounts organise the chart and receive no postings. A posting insertion locks the Book row while checking this condition, coordinating it with concurrent hierarchy changes. Changing an account commodity is also rechecked against every affected transaction, since per-asset balance could otherwise be broken after the fact.

`cash_accounts` is an explicit classification for Cash Flow reporting. Its rows may identify only non-placeholder Asset accounts. It is not inferred from a name containing “bank” or from account kind.

## Transactions and postings

A transaction is the header in `xactions`: Book, transaction id, finite timestamp, and description. A posting is one row in `xaction_bits`: transaction, account, exact amount, and optional line memo. The transaction is the event; postings are its effects. Calling either of them a “transaction line” in prose is reasonable, but the distinction matters when editing, reconciling, or attaching evidence.

SQL requires that:

- every posting references an existing transaction and account in the same Book;
- a transaction uses a given account at most once, so duplicate split lines must be combined;
- each amount is finite and non-zero;
- each transaction has at least two postings; and
- posting amounts sum to zero independently for every asset involved.

The final two rules are deferred constraint triggers. Direct SQL may insert a header and then several lines, or replace all the lines of an existing transaction, inside one database transaction. The ledger may be transiently incomplete during those statements but cannot commit incomplete or unbalanced state. There is no durable “unresolved transaction” status.

The web mutation path applies an additional normalisation boundary. `njord.transaction_preview` accepts either a simple two-account form or explicit lines. It ignores wholly blank line objects such as the register's trailing entry row, but rejects a partially filled line. It trims identifiers, parses exact amounts, rejects duplicate or placeholder accounts, calculates imbalance by asset, and produces normalised JSON. `api.create_transaction` and `api.replace_transaction` require that normalised preview to be valid before changing tables. The preview is useful feedback; the table constraints remain the ultimate protection for direct SQL.

## Reconciliation is separate from correctness

`unreconciled_postings` is a sparse workflow table keyed by the posting's natural accounting identity `(book_id, xid, acct)`. A row means “this posting still needs reconciliation.” Absence means reconciled.

Triggers add the marker for every new posting and re-add it when account or amount changes. The foreign key follows a posting identity update and removes the marker when the posting is deleted. The reconciliation RPC deletes or restores this marker; it does not modify the transaction, its balance, or its description.

Therefore three statements are independent:

- **Balanced**: each asset's postings sum to zero.
- **Correct**: the accounts, date, amounts, and evidence faithfully describe reality.
- **Reconciled**: someone matched a particular posting to an external record.

The database guarantees balanced committed transactions. It can enforce much structural correctness, but human review still determines whether the economic description is true. Reconciliation records that review without pretending to prove correctness.

## Supplemental business facts

Invoices, expenses, and jurisdiction packs attach structured evidence to the ledger rather than replacing it.

`trade_invoices` links invoice identity, party, dates, and direction to the authoritative receivable or payable posting. Allocations link positive settlement amounts to payment postings and cannot over-allocate either side. `business_expenses` and `business_expense_lines` attach vendor, receipt, net/VAT/gross, business-use, and evidence facts to ordinary transactions and postings.

The same principle applies to pack data. A Taiwan uniform invoice, Panama reportable payment, or UK VAT mapping may classify a posting, but does not maintain a second money balance. Triggers protect the referenced posting's shape, sign, date, account class, and amount where that evidence depends on them.

## Authorisation invariants

Control tables are private and reached through narrowly granted `SECURITY DEFINER` APIs. Book object privileges belong to deterministic RO, RW, and Admin capability roles, never to mutable per-user object grants. Public default `CONNECT` and routine `EXECUTE` privileges are revoked.

RO receives reads and stable/immutable functions. RW receives accounting routines and the tables enumerated by `njord.rw_table_catalog`. It may insert accounts, but an existing account can be updated only in its name, parent, pre-tax factor, default business-use percentage, and comment; identity, class, commodity, kind, and placeholder state cannot be rewritten at RW. Book identity, packs, lifecycle, and reporting currency are also outside RW. Admin receives Book-table mutation plus Admin-only APIs. A migration reapplies these profiles from an empty grant state so new objects do not become writable by accident.

No row-level-security policy currently supplies these guarantees. Database selection, `CONNECT`, role membership, object grants, function checks, foreign keys, and triggers do. That distinction is important when reviewing either SQL or deployment topology.
