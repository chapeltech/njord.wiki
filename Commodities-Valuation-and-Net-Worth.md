# Asset Valuation and Net Worth

Njord records three distinct facts:

1. the unit in which an account is kept;
2. the amount recorded by balanced ledger postings; and
3. an external estimate of what that amount is worth on a date.

This preserves historical accounting while supporting a current Net Worth view.

## Account commodities and reporting currency

Every account is denominated in one asset identifier: a currency such as GBP or USD, a metal such as XAU, a security identifier, or another unit of account. Posting amounts are exact quantities in that unit. A share account holding 125 shares therefore has a native balance of `125`, not a currency-denominated proxy.

Each Book also has an effective-dated reporting currency. Reports translate native balances into that currency; changing it does not convert accounts, rewrite transactions, or discard the previous setting. A report dated before the change uses the reporting currency that was effective then.

Transactions must still balance independently in every commodity. Valuation rates are observations for reporting, not permission to balance `+100 USD` against `-80 GBP`.

## Valuation records

Njord uses two tables because a fungible holding and a unique object are different propositions.

### Unit rates

`valuations` records a dated positive rate from one commodity to another—for example one XAU in GBP, one AAPL share in USD, or one USD in GBP. The latest rate dated no later than the report instant applies to every holding of that source commodity. Rates are directional: current SQL looks for the requested source/destination pair and does not infer the inverse or triangulate through a third currency.

If a gold account contains 2.5 XAU and the eligible XAU/GBP rate is £1,900, its market value is £4,750. A newer rate cannot leak backwards into an older report.

### Account estimates

`account_valuations` records the total estimated value of one particular fixed-asset account in a destination currency. It is appropriate for a house, unique artwork, or a particular machine whose value is not sensibly “quantity × universal unit rate.” PostgreSQL only accepts these estimates for non-placeholder Asset accounts whose kind is `fixed_asset`.

A house is therefore not one unit of a `HOUSE` commodity. For a purchase funded by £60,000 cash and a £240,000 mortgage:

```text
House fixed-asset account       +300,000 GBP
Bank account                     -60,000 GBP
Mortgage liability              -240,000 GBP
```

The house account records cost; the mortgage remains a separate debt. A later estate-agent estimate of £425,000 belongs in `account_valuations`. It does not change the £300,000 book balance. A formal accounting revaluation would require its own balanced transaction.

## Valuation sources

Book Admins configure active sources on the Book page. Unit-rate sources cover currencies, equities, bonds, options, and commodities. Property sources cover UK HPI index-linking and the open comparable-sales model. SQL restricts each provider to compatible targets and validates account type, quote basis, scaling, currency treatment, and freshness.

The quote basis distinguishes GBX from GBP, a bond price per 100 face value from a unit price, and an option premium per underlying share from a contract value. Property sources similarly retain their region, type, anchor, postcode, and evidence requirements.

Saving a source performs no network request. Source configuration defines policy; acquisition supplies evidence.

## Synchronising a Book

The appliance includes the modular Haskell `njord-price` program. Preview all configured observations currently due:

```sh
docker compose exec --user postgres njord \
  njord-price sync --book BOOK_HANDLE --dry-run
```

Remove `--dry-run` to record observations. The client reads due requirements from SQL, acquires from each configured provider without fallback, and writes the complete batch in one transaction. A failure records nothing. A dry run still contacts providers and may consume quota; no background schedule runs.

Successful writes append typed evidence and refresh the canonical `valuations` or `account_valuations` row. PostgreSQL verifies the locked source, quote basis, scaling, freshness, and foreign-exchange policy. [Valuation Sources and Price Synchronisation](Valuation-Sources-and-Price-Synchronisation) provides the provider catalogue, evidence contract, property models, credentials, and command reference.

## Valuation precedence

Net Worth is an as-of-date report over non-zero, non-placeholder Asset and Liability accounts. For each account, current SQL uses this precedence:

1. a fixed-asset Asset account uses its latest total account estimate in the selected reporting currency at or before the date;
2. an account already denominated in the reporting currency uses its posted balance;
3. another commodity uses its posted quantity multiplied by the latest eligible unit rate; and
4. without an eligible rate, its market value is unknown.

The report shows the native quantity, market value, and provenance: **Account estimate**, **Book balance**, **Book value fallback**, **Unit rate**, or **Missing valuation**, with the observation date where one exists.

A fixed asset without a market estimate falls back to its reporting-currency book balance and is labelled **Book value fallback**. The page also warns that the market estimate is missing. Consequently a numeric total can still contain a book-value fallback; do not describe it as fully marked to market.

For a genuinely missing commodity rate, Njord leaves the account value unknown. Asset, liability, and Net Worth totals depending on it also remain unknown instead of omitting the holding.

## Net Worth and the Balance Sheet

The calculation is:

```text
Net Worth = estimated Assets - outstanding Liabilities
```

Net Worth does not display Equity accounts or Income and Expense balances. It is a valuation view, not a journal entry and not a statutory balance sheet. A £125,000 unrealised increase in the house estimate can raise Net Worth without changing accounting profit or equity.

The [Balance Sheet](Balance-Sheet-and-Equity) answers a different question. It uses posted book values, includes accounting Equity, and computes Current Earnings from Income and Expenses. Neither report writes valuation observations back to the ledger.

Market value is not necessarily realisable value. Selling costs, taxes, liquidity, spreads, legal restrictions, and estimation uncertainty remain relevant. Njord records evidence; it does not certify the estimate.

## Historical Net Worth

![Net Worth history bar chart showing dated values in GBP](images/net-worth-history.png)

*Historical bars use the postings and valuations available at each observation date.*

The report includes a generic single-series bar chart with twelve chronological observations by default. The final point is the selected as-of day; earlier points are month ends. Each point recomputes Net Worth using only postings and valuations dated no later than that historical point, so a later-dated price does not leak backwards. Adding or correcting a backdated posting or valuation will, appropriately, change the historical chart.

Missing historical rates can produce missing chart points. A reporting-currency change inside the chart’s span also deserves care: current SQL values each point in the currency effective on that point’s date, while the chart presents one reporting-currency suffix from the selected report date. Such points are not directly comparable across the change without an explicit normalisation.

Review source dates, provenance, book-value fallbacks, and validation messages during [Period-End Procedures](Period-End-Review). The open comparable-sales property model is an inspectable estimate based on public data, not a portal AVM, lender valuation, or professional survey.
