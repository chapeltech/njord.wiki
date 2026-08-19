# Book and Access Administration

Njord separates appliance administration from ledger administration. Ownership of one Book grants no authority over other Books or installation-wide identities.

## Administrative scopes

An installation contains one control database and one physical PostgreSQL database per **Book**. The control database holds identities, global administration, the Book catalogue, membership, and provisioning state. Each Book database holds its ledger, settings, and reports.

This distinction appears in the top navigation:

- **Books** lists the Books you may use. It is not tied to a selected Book.
- **Admin** manages installation-wide people and is visible only to a global administrator.
- After you select a Book, **Accounts**, **Journal**, and **Reports** appear for that Book.

Book cards and navigation items are ordinary links, so middle-click and the browser’s “open in new tab” command can hold separate Books in separate tabs.

Book cards currently route through an Admin-only settings component. RO and RW members can open their permitted accounting workspace directly at `/?page=accounts&book=HANDLE`; see [Current Limitations](Current-Limitations-and-Future-Work).

## Creating a Book

On **Books**, choose **Add book** and supply:

| Field | Meaning |
|---|---|
| Identifier | The permanent database handle. It starts with a lowercase letter, contains only lowercase letters, digits, `_`, or `-`, and is at most 63 characters. |
| Book name | The editable name shown to people, such as `Doodles Household` or `Acme Plastics Ltd`. |
| Owner or entity | Household, sole trader, partnership, company, charity, trust, or other organisation. |
| Reporting asset | The initial currency in which reports are presented. |

The identifier is also the physical PostgreSQL database name. Choose a short, durable handle such as `doodles` or `acme_plastics`; renaming the display name later does not rename the database. Njord rejects reserved or duplicate handles.

Creation provisions the database, loads its schema and standard account tree, assigns the creator **Admin**, and exposes the Book when ready. The default limit is 32 Books, matching the gateway's resident-adapter capacity; changing it is an operator capacity decision.

A new form defaults to household and GBP. Country-pack activation is explicit and never inferred from a Book’s name or currency; see [Jurisdiction Pack Model](How-Jurisdiction-Packs-Work).

## Settings and lifecycle

The Book page combines two kinds of data: ledger settings from the selected Book database and its access list from the control database. Only a Book Admin can change these administrative settings.

The display name and entity type are editable. Njord refuses to change the entity back to household while a business-pack profile remains active. The identifier remains permanent.

Reporting currency has history rather than a destructive conversion:

- Before the first transaction, changing it replaces the initial currency and updates matching standard accounts.
- After transactions exist, a change needs an effective date no later than today. Old entries are not redenominated; dated reports use the currency applicable on their date.

Moving country does not require rewriting history. It may require new accounts, valuation data, and an explicitly configured jurisdiction pack. Read [Asset Valuation and Net Worth](Commodities-Valuation-and-Net-Worth) before using a non-currency commodity or valuing assets across currencies.

### Valuation sources

Book Admins configure valuation sources on the Book page. A market source maps a provider instrument to a commodity and records the selected field, quoted units, scaling, conversion asset, and refresh interval. A property source maps a provider and its evidence inputs to one fixed-asset account. SQL restricts providers to their supported asset classes and validates every accounting choice.

Saving a source performs no network request. Run `njord-price sync --book HANDLE` explicitly; it uses the configured provider without fallback and records the complete batch in one transaction. See [Valuation Sources and Price Synchronisation](Valuation-Sources-and-Price-Synchronisation).

Archiving is reversible. Permanent deletion first requires archiving and entry of the exact display name. It removes the physical database and catalogue entry and is recoverable only from a cluster backup. Verify the procedure in [Backup, Restore, and Maintenance](Protecting-and-Maintaining-Data) first.

## Installation-wide identities

Njord authenticates a person through GitHub but keys that identity by GitHub’s immutable numeric account ID. A changed GitHub login can update the displayed login without turning the person into somebody else.

At invitation time Njord creates a PostgreSQL role named from the current normalised GitHub login. That role name remains permanent after a GitHub rename. The internal UUID and database role are implementation identities, not accounting fields.

PostgreSQL roles form the PostgREST authorisation boundary. The appliance exposes no network SQL service.

## Administrative roles

A **global administrator** may open Admin, invite a person without granting a Book, and disable or re-enable admitted people. This grants no automatic Book access. A **Book Admin** manages one Book’s settings and membership but receives no global administration.

At authenticated startup, Njord ensures that `NJORD_ADMIN_GITHUB_LOGIN` has a prepared identity or invitation, resolving it through GitHub only when necessary, then re-enforces global administration. Changing the setting adds the new principal without revoking the previous Admin. Creating a Book makes its creator a Book Admin. The web interface does not promote global administrators; that remains startup configuration or a trusted-operator operation outside ordinary Book administration.

## Book access levels

Open a Book and use its **Access** section to add a GitHub login or change an existing member.

| Level | Intended use | Effective authority |
|---|---|---|
| **RO** | Reviewer, accountant, or interested family member | Read accounts, transactions, reconciliations, settings, and reports. Cannot alter the ledger. |
| **RW** | Bookkeeper or day-to-day collaborator | Everything in RO, plus ordinary accounting work: transactions, explicitly supported account edits, reconciliation, invoices, evidence, valuations, and enabled pack records. Cannot change Book identity, reporting currency, business-pack configuration, lifecycle, or access. |
| **Admin** | Book owner or responsible administrator | Full Book configuration and data maintenance, archive/delete controls, and the Book access list. Still not a PostgreSQL owner, superuser, or global administrator. |

RW is intentionally not blanket table ownership. New tables remain read-only until SQL explicitly classifies them as safe for accounting editors. Database constraints and grants enforce the same boundary behind both the web interface and PostgREST.

Every Book must retain at least one Admin. The interface prevents you from demoting or removing yourself; use another Book Admin to do that. Removing Book access does not remove the person from other Books or from the installation’s admitted-person list.

## Invitation lifecycle

There are two invitation paths:

1. A global administrator enters a GitHub login on **Admin**. The person is admitted to the installation but receives no Book access.
2. A Book Admin enters a GitHub login in a Book’s Access section and chooses RO, RW, or Admin. This admits the identity if necessary and assigns that Book membership.

In both cases the gateway resolves the login through GitHub before SQL records the invitation. The invitation is anchored to the returned numeric GitHub ID rather than a mutable login.

The status **Pending** means the invited GitHub identity has not yet completed its first successful Njord OAuth login. On that callback Njord binds the authenticated numeric ID to the prepared principal and the status becomes **Active**. A person who was not invited receives neither a session nor access to a Book.

Other statuses have literal meanings: **Disabled** is an administrator-enforced installation-wide block; **Revoked** or **Expired** describes an invitation that can no longer be accepted; **Direct** is a principal without a GitHub identity binding. Ordinary web invitations should progress from Pending to Active.

Disabling an ordinary person on Admin is stronger than removing one Book membership. It revokes their web sessions, prevents their PostgreSQL role from logging in, removes its effective Book capability memberships, and terminates existing database sessions. Re-enabling restores only the Book memberships still present in the control catalogue. A global administrator cannot disable themselves or another global administrator through this page.

## Sharing example

Priya owns `acme_plastics`; Sam enters purchases and Jo reviews the year end.

1. Priya opens **Books**, then **Acme Plastics**, then the Access section.
2. She adds Sam’s exact GitHub login as **RW** and Jo’s as **RO**.
3. Sam and Jo each visit the public Njord URL and sign in with the invited GitHub account. Their rows change from Pending to Active.
4. Sam can edit the ledger but cannot change the reporting currency, configure a country pack, or alter membership. Jo can inspect reports and evidence without writing.
5. If Sam leaves, Priya removes Sam from this Book. If Sam must lose access to the entire installation, a global administrator disables Sam on **Admin**.

Permissions limit who may act; they do not replace review, backups, or separation of duties. Continue with [Internet Deployment and GitHub Authentication](Internet-Deployment-and-GitHub-Login) for authentication setup and [Security Architecture](Security-and-Trust-Boundaries) for the enforcement model.
