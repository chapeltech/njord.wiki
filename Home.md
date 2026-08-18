# Njord

Njord is a self-hosted accounting and tax-preparation appliance built around
PostgreSQL, PostgREST, and Elm. Its ledger rules, reports, labels, translations,
and jurisdiction-specific working papers live in SQL; the web interface renders
what the database describes.

The handbook assumes no previous accounting study. It introduces the subject
through ordinary transactions, then develops the formal vocabulary when that
vocabulary becomes useful.

## Try it locally

Install Docker with Compose, clone the
[Njord repository](https://github.com/chapeltech/njord), and run:

```sh
docker compose pull
NJORD_ALLOW_UNAUTHENTICATED=1 NJORD_INSTALL_EXAMPLES=1 \
  docker compose up -d
```

Open <http://127.0.0.1:8080>. This mode deliberately has no authentication and
must remain local. The example installation contains household, UK company,
Panama property, and Taiwan manufacturing Books.

## Scope

Njord maintains books and produces accounting reports and preparation working
papers. It does not make tax judgements, submit returns, provide legal advice,
or replace review by the people responsible for an entity's records. The
country-pack chapters state their supported scope and omissions precisely.
Before relying on real data, read
[Current Limitations and Future Work](Current-Limitations-and-Future-Work).

For a compact lookup rather than a linear reading path, use the
[Glossary](Glossary),
[Transaction Pattern Cookbook](Transaction-Pattern-Cookbook),
[Report Matrix](Report-Matrix), or
[Country Pack Scope Matrix](Country-Pack-Scope-Matrix).
