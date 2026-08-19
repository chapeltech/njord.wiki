# Njord

Njord is a self-hosted accounting and tax-preparation appliance. It maintains
double-entry Books, financial statements, valuation evidence, and
jurisdiction-specific working papers through a browser interface.

The documentation assumes no accounting background. It begins with transaction
entry in a populated household Book, then introduces accounting terminology and
formal reports as they become necessary.

## Local demonstration

Install Docker with Compose, clone the
[Njord repository](https://github.com/chapeltech/njord), and run:

```sh
docker compose pull
NJORD_ALLOW_UNAUTHENTICATED=1 NJORD_INSTALL_EXAMPLES=1 \
  docker compose up -d
```

Open <http://127.0.0.1:8080>. This unauthenticated mode is restricted to local
evaluation. The example installation contains household, UK company, Panama
property, and Taiwan manufacturing Books.

## Product boundary

Njord maintains books and produces accounting reports and preparation working
papers. Tax judgement, return submission, legal advice, and responsible review
remain outside the product boundary. Each jurisdiction-pack chapter defines its
supported scope. Before relying on real data, read
[Current Limitations](Current-Limitations-and-Future-Work).

For a compact lookup rather than a linear reading path, use the
[Glossary](Glossary),
[Transaction Patterns](Transaction-Pattern-Cookbook),
[Report Reference](Report-Matrix), or
[Jurisdiction Pack Scope](Country-Pack-Scope-Matrix).
