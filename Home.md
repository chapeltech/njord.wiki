# Njord

Njord is a self-hosted accounting and tax-preparation appliance built around
PostgreSQL, PostgREST, and Elm. Its ledger rules, reports, labels, translations,
and jurisdiction-specific working papers live in SQL; the web interface renders
what the database describes.

The handbook assumes no previous accounting study. It introduces the subject
through ordinary transactions, then develops the formal vocabulary when that
vocabulary becomes useful.

## Choose a route

- **I want to understand Njord:** begin with
  [Njord in One Page](Njord-in-One-Page), then
  [tour the Demo Books](Touring-the-Demo-Books).
- **I want to learn bookkeeping:** follow
  [Your First Transaction](Your-First-Transaction) through
  [Period-End Review](Period-End-Review).
- **I run a business:** start with
  [Sales and Purchases Across Time](Sales-and-Purchases-Across-Time), then
  choose the [UK](UK-Company-Pack),
  [Panama](Panama-Business-and-Property-Pack), or
  [Taiwan](Taiwan-Business-and-Manufacturing-Pack) pack.
- **I want to run the appliance:** see [Running Njord](Running-Njord),
  [Internet Deployment and GitHub Login](Internet-Deployment-and-GitHub-Login),
  and [Protecting and Maintaining Data](Protecting-and-Maintaining-Data).
- **I want to inspect or extend the system:** begin with
  [Architecture and SQL Authority](Architecture-and-SQL-Authority).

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
