# Expense Evidence and Capital Expenditure

A bank statement establishes that money moved. It does not usually establish business purpose, indirect tax, or whether a purchase is an expense or asset. Njord therefore keeps three linked records: authoritative ledger postings, factual evidence metadata, and explicit jurisdiction mappings.

The ledger transaction can be entered in the browser. Structured vendor and expense-evidence records currently lack complete browser editors and require authorised SQL; see [Current Limitations](Current-Limitations-and-Future-Work).

## Expense evidence

A normal balanced transaction may be annotated with a *business expense* record containing:

- an optional vendor;
- invoice number, invoice date, and supply date;
- the business purpose;
- a receipt URI;
- free-form notes; and
- line-level net, VAT, gross, business-use fraction, and notes.

The receipt URI references evidence; Njord does not archive the document. Backup procedures must preserve the referenced object.

Line metadata separates treatments on one document, such as accommodation, employee subsistence, client hospitality, parking, and VAT on a hotel invoice.

These fields neither calculate tax nor replace posting amounts. Partial evidence is permitted; missing or inconsistent metadata creates review work without changing a valid ledger transaction.

## Counterparty records

Njord currently has two generic counterparty concepts:

- a **vendor** identifies the supplier attached to expense evidence; and
- a **trade party** is a customer or supplier used by the invoice-allocation and ageing model.

The records are not automatically linked. A cash purchase may require only a vendor. An outstanding supplier invoice requires a trade party and may also carry expense evidence. Similar names do not establish identity.

## Business purpose and use

The business purpose should explain the connection between the purchase and the activity, not merely repeat the account name. “Dinner” says little; “meal for two employees travelling to the Bristol conference” is reviewable. “Client entertainment” is likewise more useful when it identifies the client and occasion.

Each account has a default business-use fraction, and an expense line may override it. This captures a factual allocation such as 60% business use of a mobile telephone bill. It is not itself a tax ruling. Different jurisdictions can restrict deductions or indirect-tax recovery even where an item is wholly for the business.

When one invoice contains genuinely different purposes, a split transaction is normally clearer than applying a rough fraction to an undifferentiated total.

### Example: a conference trip

Suppose one card payment covers:

- rail travel for an employee;
- the employee's subsistence;
- dinner for a prospective client; and
- recoverable or non-recoverable VAT.

Record one balanced split transaction, but use separate expense and tax-control lines. Attach the common vendor, invoice, receipt, and trip purpose to the transaction; attach the relevant net/VAT/gross and business-use facts to each line. Then map the expense accounts separately under the applicable country pack.

The ledger retains one card payment while each component remains independently reviewable.

## Revenue and capital expenditure

A *revenue expense* is consumed in earning income over the ordinary operating period: routine repairs, rent, consumables, and professional fees are common examples. A *capital expenditure* acquires or substantially improves a resource expected to benefit more than one period: machinery, a building, or a major improvement may qualify.

Classification follows the nature of the expenditure, not its payment method or size alone.

| Event | Typical accounting treatment |
|---|---|
| Repair a broken component to its previous condition | Expense the repair |
| Add a new production capability | Capitalise as an asset |
| Buy a machine | Record a fixed asset |
| Pay a refundable property deposit | Record an asset, not rent expense |
| Repay mortgage principal | Reduce the liability |
| Pay mortgage interest | Record an expense |

An invoice may contain both repair and improvement work. Split such amounts when their treatments differ.

In Njord, an account's financial-statement class and operational kind are separate. A machine or building is normally a non-placeholder Asset account with the `fixed_asset` kind. That classification makes it available to fixed-asset and valuation-aware reports; it does not decide its tax treatment.

## Cost, depreciation, and market value

These three quantities answer different questions:

- **Historical cost** is the posted amount paid to acquire and prepare the asset for use, subject to the chosen accounting policy.
- **Depreciation** allocates depreciable book cost across periods. It is an accounting entry, not an estimate of resale value.
- **Market value** is an observation of what the asset may currently be worth.

For a machine bought for £60,000, the acquisition ordinarily debits a fixed-asset account and credits bank or a payable. A later depreciation entry debits depreciation expense and credits accumulated depreciation. Njord does not silently generate that entry from the passage of time: the ledger must contain the depreciation that the accounts are to report.

An `account_valuations` row may record a dated total estimate for a unique asset such as a particular house. That estimate feeds valuation-aware Net Worth reporting. It never rewrites historical cost, posts depreciation, or creates a capital allowance.

This is why a house can have all of the following at once:

- a fixed-asset account at posted book cost;
- an accumulated-depreciation account, if the applicable accounting policy uses one;
- a mortgage liability with separate principal and interest entries; and
- dated external valuation observations.

The [Balance Sheet](Balance-Sheet-and-Equity) uses posted accounting values. [Asset Valuation and Net Worth](Commodities-Valuation-and-Net-Worth) explains why Net Worth may use a different current estimate.

## Jurisdiction extensions

The generic evidence model contains facts. Country packs add explicit classifications and specialist schedules:

- The **UK pack** has an account-level Fixed Asset Ledger Schedule showing opening book value, movement, closing book value, and the latest estimate. It is not a per-item depreciation register. Corporation Tax and VAT mappings remain independent of the fixed-asset classification.
- The **Panama property extension** maps accounts to a particular property and to repair, capital-improvement, depreciation, or manual-review treatments. Its Repairs vs Capital Schedule exposes posting-level classifications; it does not decide whether the legal facts make a cost deductible.
- The **Taiwan manufacturing extension** has explicit equipment records for machines, moulds, and auxiliary equipment, with acquisition facts and links to asset, accumulated-depreciation, and depreciation-expense accounts. Its equipment register derives cost and depreciation from the ledger.

Operational metadata explains, but never replaces, postings.

## Indirect-tax evidence

Retain net, tax, and gross amounts so that documents can be compared with ledger and indirect-tax treatment. A tax number or tax amount does not establish recoverability.

For example, client hospitality may be a genuine company expense supported by a perfect receipt while its input tax or income-tax deduction is restricted. Conversely, a capital purchase may carry recoverable input tax even though the net cost belongs on the Balance Sheet rather than in the current-period Profit & Loss.

Record factual evidence, post the accounting treatment, and apply jurisdiction mappings separately. A later tax conclusion must not rewrite historical facts.

## Evidence checklist

For a material purchase, aim to make the following recoverable without relying on memory:

| Question | Njord record |
|---|---|
| Who supplied it? | Vendor and, where relevant, trade party |
| What document identifies it? | Invoice number and dates |
| What was supplied? | Transaction description and line memo |
| Why was it for the business? | Business purpose |
| Where is the evidence? | Receipt URI |
| Which parts were business use? | Default or line-level business-use fraction |
| What were the document components? | Net, VAT, and gross metadata |
| How was it accounted for? | Balanced ledger postings |
| How is it treated for a particular regime? | Country-pack mappings |

Evidence and accounting entries require separate review: neither validates the other.

Continue with [Accounting Profit and Taxable Profit](Accounting-Profit-and-Taxable-Profit).
