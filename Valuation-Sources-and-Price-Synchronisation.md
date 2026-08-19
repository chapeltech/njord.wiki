# Valuation Sources and Price Synchronisation

Net Worth requires current values for securities, commodities, currencies, and unique assets. Njord separates evidence acquisition from accounting policy:

1. A Book Admin configures a valuation source.
2. SQL determines which sources are due and the exact quote basis required.
3. `njord-price` obtains typed observations from the configured providers.
4. SQL validates, stores, scales, converts, and selects the value used by reports.

Provider code never chooses the Book's reporting currency, price field, conversion rate, or Net Worth treatment.

## Source configuration

Open **Books**, select the Book, and locate **Valuation sources**. The status shows the configured and currently due source counts.

![The Book page showing the market-instrument valuation-source form](images/valuation-sources.png)

*Valuation-source configuration is part of Book administration.*

Market instruments require:

- the asset held by the Book and the destination asset;
- an asset class and compatible provider;
- the provider's instrument identifier and, where applicable, venue;
- quote currency, quote asset, unit, quantity, and contract multiplier;
- the selected price field, scale, and refresh interval.

Unique fixed assets require the account, destination asset, provider reference, refresh interval, and provider-specific property inputs. Source configuration is restricted to Book Admins. Saving a source performs no network request.

## Explicit synchronisation

Preview all due observations from inside the appliance:

```sh
docker compose exec --user postgres \
  njord njord-price sync --book BOOK_HANDLE --dry-run
```

Remove `--dry-run` to record the observations:

```sh
docker compose exec --user postgres \
  njord njord-price sync --book BOOK_HANDLE
```

Use `--refresh` to bypass the HTTP cache or `--at YYYY-MM-DD` to request an explicit valuation date. Provider credentials are passed as environment variables, for example:

```sh
docker compose exec --user postgres \
  -e TWELVE_DATA_API_KEY="$TWELVE_DATA_API_KEY" \
  njord njord-price sync --book investments
```

The command obtains every due observation before opening the write transaction. A provider or database failure records none of the batch. `--dry-run` writes nothing but still contacts providers and may consume quota. Synchronisation has no automatic fallback and is not scheduled in the background.

## Providers

| Provider | Supported observations | Authentication |
|---|---|---|
| Twelve Data | Equities, bonds, commodities, currencies | API key |
| MarketData.app | Equities and listed options | Bearer token |
| ECB | EUR-based currency reference rates | None |
| Interactive Brokers | Equities, bonds, options, commodities, currencies | Authenticated IBKR session or token |
| UK House Price Index | Index-linked residential-property estimate | None |
| UK Open AVM | Experimental comparable-sales property estimate | None |

Run `njord-price providers` for the complete CLI capability catalogue. Its separate `manual` backend emits typed market or property evidence, but it cannot currently ingest that evidence into a Book and is not a selectable synchronisation source. Provider adapters are independent modules; a source mapping names one provider explicitly and never falls through to another.

IBKR uses its REST-style Web API but has no anonymous quote endpoint. It requires the numeric contract identifier (`conid`), an authenticated session, and the relevant market-data entitlement. The adapter records whether the snapshot is real-time, delayed, frozen, or unavailable.

## Quote basis

A number without a unit is insufficient valuation evidence. The source mapping records the provider convention explicitly:

- an LSE equity may be quoted in GBX rather than GBP;
- a bond price commonly applies to 100 units of face value;
- an option premium may be per underlying share while one contract controls 100 shares;
- a metal price may be per troy ounce.

SQL verifies that the observation currency, unit, quantity, and multiplier match the active mapping. It then applies the configured field and scale. This prevents a valid provider response from being interpreted under the wrong basis.

## Property evidence

**UK House Price Index** scales a dated anchor value by the change in the official regional and property-type index. It is not address-specific and cannot observe condition, alterations, tenure, or street-level variation.

**UK Open AVM** uses official postcode, completed-sale, and HPI data to produce an experimental comparable-sales estimate for supported existing freehold houses in England and Wales. It rejects insufficient or inconsistent evidence. Its range is a model spread, not a calibrated confidence interval, survey, mortgage valuation, or asking price.

Neither adapter scrapes Rightmove or Zoopla. A licensed commercial estimate or professional valuation remains external evidence until a supported manual-ingestion path is added; an authorised operator may record it through SQL.

## Evidence and security

Every accepted observation retains provider identity, observation and retrieval times, quote basis, raw values, freshness, source reference, request fingerprint, licence, and available model metadata. Observations are append-only; later evidence does not erase the earlier record.

Credentials remain runtime configuration and are excluded from fingerprints and source references. Authenticated remote providers require HTTPS. Acquisition requests reject redirects. Property lookups and caches may contain sensitive location data; protect them to the same standard as the Book.

The default sync connection uses the appliance's local PostgreSQL socket. If a direct deployment uses `--database-uri`, avoid passwords on the command line; prefer a local socket, libpq service, or password file.

See [Asset Valuation and Net Worth](Commodities-Valuation-and-Net-Worth) for report precedence and historical valuation semantics.
