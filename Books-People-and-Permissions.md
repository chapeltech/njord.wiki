# Books, People, and Permissions

Njord separates the administration of the appliance from the administration of its ledgers. This matters because a person who owns one company’s books should not thereby control every person or every other Book on the server.

## The two administrative scopes

An installation contains one **control database** and one physical PostgreSQL database for each **Book**.

The control database contains the list of admitted people, the global-administrator grant, the Book catalogue, Book membership, and provisioning state. It contains no journal entries. Each Book database contains that Book’s accounts, transactions, reconciliation work, settings, and reports.

This distinction appears in the top navigation:

- **Books** lists the Books you may use. It is not tied to a selected Book.
- **Admin** manages installation-wide people and is visible only to a global administrator.
- After you select a Book, **Accounts**, **Journal**, and **Reports** appear for that Book.

Click a Book card to open its Book page. Because cards and navigation items are ordinary links, middle-click and the browser’s “open in new tab” command work normally. Separate browser tabs can therefore hold separate Books without application-level tabs.

There is a current exception for RO and RW members: the card routes through the Admin-only Book-settings/ACL composite and may return an authorisation error. The member still has the advertised accounting access; `/?page=accounts&book=HANDLE` opens it directly. This navigation defect is tracked in [Current Limitations and Future Work](Current-Limitations-and-Future-Work).

## Creating a Book

On **Books**, choose **Add book** and supply:

| Field | Meaning |
|---|---|
| Identifier | The permanent database handle. It starts with a lowercase letter, contains only lowercase letters, digits, `_`, or `-`, and is at most 63 characters. |
| Name | The editable name shown to people, such as `Doodles Household` or `Acme Plastics Ltd`. |
| Owner or entity | Household, sole trader, partnership, company, charity, trust, or other organisation. |
| Reporting asset | The initial currency in which reports are presented. |

The identifier is also the physical PostgreSQL database name. Choose a short, durable handle such as `doodles` or `acme_plastics`; renaming the display name later does not rename the database. Njord rejects reserved or duplicate handles.

Creation is a control-plane operation. Njord records the intent, provisions the database, loads its schema and standard account tree, assigns the creator **Admin** access, and exposes the Book only when it is ready. The control catalogue’s default creation limit is 32 Books, matching the gateway’s default capacity of 32 resident Book adapters. Raising either limit is an operator capacity decision, not an ordinary Book setting.

A new Book defaults to a household and GBP only as form defaults. Njord never guesses a country pack from the Book’s name or currency. Business and jurisdiction settings are explicit; see [How Jurisdiction Packs Work](How-Jurisdiction-Packs-Work).

## Book settings and lifecycle

The Book page combines two kinds of data: ledger settings from the selected Book database and its access list from the control database. Only a Book Admin can change these administrative settings.

The display name and entity type are editable. Njord refuses to change the entity back to household while a business-pack profile remains active. The identifier remains permanent.

Reporting currency has history rather than a destructive conversion:

- Before the first transaction, changing it replaces the initial currency and updates matching standard accounts.
- After transactions exist, a change needs an effective date no later than today. Old entries are not redenominated; dated reports use the currency applicable on their date.

Moving country therefore does not require rewriting history. It may require new accounts, valuation data, and a deliberately configured jurisdiction pack. Read [Commodities, Valuation, and Net Worth](Commodities-Valuation-and-Net-Worth) before using a non-currency commodity or valuing assets across currencies.

Archiving a Book is reversible. An archived Book remains addressable and can be restored from its Book page. Permanent deletion is deliberately harder: first archive the Book, then type its exact display name. Deletion removes the whole physical database and its catalogue entry. It is recoverable only from a cluster backup, so verify the procedure in [Protecting and Maintaining Data](Protecting-and-Maintaining-Data) first.

## People are installation-wide identities

Njord authenticates a person through GitHub but keys that identity by GitHub’s immutable numeric account ID. A changed GitHub login can update the displayed login without turning the person into somebody else.

At invitation time Njord also creates a PostgreSQL role whose name is the normalised GitHub login then in use. That role name is deliberately permanent even if the GitHub login later changes. The UUID shown internally is an implementation identity; neither it nor a database role name is an accounting field.

The packaged appliance does **not** expose PostgreSQL over the network. These PostgreSQL roles still form the database authorisation boundary used by PostgREST. They also preserve a coherent design for a future, separately secured direct-SQL facility; no password-based network SQL service exists today.

## Global Admin and Book Admin are different

A **global administrator** may open the installation-wide Admin page, invite a person without giving them a Book, and disable or re-enable ordinary admitted people. Global Admin does not automatically confer access to every Book.

A **Book Admin** manages one Book’s settings and membership. Book Admin does not confer global administration and does not reveal the global Admin page.

The initial login named by `NJORD_ADMIN_GITHUB_LOGIN` is invited and granted global administration during the first authenticated start. Creating a Book makes its creator a Book Admin. The web interface does not promote additional global administrators; that remains a trusted-operator operation outside ordinary Book administration.

## Per-Book access levels

Open a Book and use its **Access** section to add a GitHub login or change an existing member.

| Level | Intended use | Effective authority |
|---|---|---|
| **RO** | Reviewer, accountant, or interested family member | Read accounts, transactions, reconciliations, settings, and reports. Cannot alter the ledger. |
| **RW** | Bookkeeper or day-to-day collaborator | Everything in RO, plus ordinary accounting work: transactions, explicitly supported account edits, reconciliation, invoices, evidence, valuations, and enabled pack records. Cannot change Book identity, reporting currency, business-pack configuration, lifecycle, or access. |
| **Admin** | Book owner or responsible administrator | Full Book configuration and data maintenance, archive/delete controls, and the Book access list. Still not a PostgreSQL owner, superuser, or global administrator. |

RW is intentionally not blanket table ownership. New tables remain read-only until SQL explicitly classifies them as safe for accounting editors. Database constraints and grants enforce the same boundary behind both the web interface and PostgREST.

Every Book must retain at least one Admin. The interface prevents you from demoting or removing yourself; use another Book Admin to do that. Removing Book access does not remove the person from other Books or from the installation’s admitted-person list.

## Invitations and status

There are two useful invitation paths:

1. A global administrator enters a GitHub login on **Admin**. The person is admitted to the installation but receives no Book access.
2. A Book Admin enters a GitHub login in a Book’s Access section and chooses RO, RW, or Admin. This admits the identity if necessary and assigns that Book membership.

In both cases the gateway resolves the login through GitHub before SQL records the invitation. The invitation is anchored to the returned numeric GitHub ID, not merely to a spelling that another account might later acquire.

The status **Pending** means the invited GitHub identity has not yet completed its first successful Njord OAuth login. On that callback Njord binds the authenticated numeric ID to the prepared principal and the status becomes **Active**. A person who was not invited receives neither a session nor access to a Book.

Other statuses have literal meanings: **Disabled** is an administrator-enforced installation-wide block; **Revoked** or **Expired** describes an invitation that can no longer be accepted; **Direct** is a principal without a GitHub identity binding. Ordinary web invitations should progress from Pending to Active.

Disabling an ordinary person on Admin is stronger than removing one Book membership. It revokes their web sessions, prevents their PostgreSQL role from logging in, removes its effective Book capability memberships, and terminates existing database sessions. Re-enabling restores only the Book memberships still present in the control catalogue. A global administrator cannot disable themselves or another global administrator through this page.

## A practical sharing sequence

Suppose Priya owns `acme_plastics` and wants Sam to enter purchases while Jo reviews the year end.

1. Priya opens **Books**, then **Acme Plastics**, then the Access section.
2. She adds Sam’s exact GitHub login as **RW** and Jo’s as **RO**.
3. Sam and Jo each visit the public Njord URL and sign in with the invited GitHub account. Their rows change from Pending to Active.
4. Sam can edit the ledger but cannot change the reporting currency, configure a country pack, or alter membership. Jo can inspect reports and evidence without writing.
5. If Sam leaves, Priya removes Sam from this Book. If Sam must lose access to the entire installation, a global administrator disables Sam on **Admin**.

Permissions limit who may act; they do not replace review, backups, or separation of duties. Continue with [Internet Deployment and GitHub Login](Internet-Deployment-and-GitHub-Login) for authentication setup and [Security and Trust Boundaries](Security-and-Trust-Boundaries) for the enforcement model.
