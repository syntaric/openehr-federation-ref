# openEHR Federation Tier — reference implementation

[![CI](https://github.com/syntaric/openehr-federation-ref/actions/workflows/ci.yml/badge.svg)](https://github.com/syntaric/openehr-federation-ref/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

A working implementation of *Proposal for Federation Tier with AQL* v1.1.0 — one
AQL endpoint in front of many openEHR CDRs.

A client sends one query. The gateway works out which nodes could hold records
for the patient, rewrites the query into each node's own `ehr_id`, dispatches in
parallel, merges the results, and answers with per-node provenance attached. The
client never learns the nodes' internal identifiers, and no node learns the
patient identifier.

## What this is

The specification's reference implementation. It shows that the specification
can be implemented, and how. The conformance matrix mirrors spec §17 one-to-one,
and the build fails when coverage regresses.

- **AQL fan-out** with subject→`ehr_id` rewriting, an identifier hygiene gate,
  result merge, `meta.federation.endpoints` provenance per node (N40), and
  per-row attribution in `meta.federation.row_endpoints` (N45). The
  `FROM ENDPOINT` list is optional: `FROM ENDPOINT p CONTAINS …` projects
  endpoint attributes while localization still picks the nodes.
  All-or-nothing by default — a node that did not answer is a `504`, one that
  answered with an error a `424`, both with the envelope in the error body —
  and best-effort by opt-in (`openEHR-federation-completeness: partial`, N37)
- **Stored-query registry** (§12.7, N44): `PUT` a definition once at the
  gateway, invoke it by name, and it fans out like inline AQL with the
  `query_parameters` bound in
- **Byte-identical `/v1/ehr/**` proxy** with follow-up routing on `ehr_id` and
  `creating_system_id` (N22/N23/N36/N41), and integrity incidents on an `ehr_id`
  collision (N42)
- **`OPTIONS {base}/` self-description** (N30)
- **Outbound OAuth2** — RFC 7523 private-key JWT client assertion, or RFC 6749
  client secret — configured per endpoint, credentials encrypted at rest
- **Localization SPI** (N4/§14) with the conformant ask-all fallback and two
  documented stubs for regional bindings

## What this is not

It implements §1–§18 of the specification and little else. It has no operator
console, no telemetry store, no health monitoring and no regional Annex B
adapters: the specification leaves those to the deployment.

Before you deploy it:

- **It does not authenticate its callers.** There is no inbound auth of any
  kind, in any profile. The specification defines the federation tier's
  behaviour, not who may invoke it, and authorization models differ by
  jurisdiction and deployment. **Anything that can reach this port can query the
  federation, so put it behind your own access control.** That includes
  `PUT /v1/definition/query/**`: anyone who can reach the port can store a named
  query. The gateway forwards `Authorization` to member nodes unchanged. The
  §13.4 decisions this leaves to a deployment are in
  [docs/security.md](docs/security.md).
- **The member registry has no write API.** It is applied from a document at
  startup. A write API would need authorization, which is left to the deployment
  as above. The stored-*query* registry does have one, defined by ITS-REST. It
  holds AQL text and no membership.
- **There is no consent service, and none is required.** Under N27a a deployment
  without one is fully conformant. Consent is enforced at each member node
  (N27).

## Specification conformance

Conformant with respect to **§1–§18**, the normative body of *Proposal for
Federation Tier with AQL* v1.1.0 (Antora component `federation-aql`, CC0),
approved by the openEHR Specifications Editorial Committee (SEC) on 2026-10-12.
Every section of that normative body is implemented here.

`ConformanceMatrixTest` checks this: every point in CP-1..CP-42 has to be covered
by a tagged test or deferred with a reason. All four deferrals are node-side,
operator or deployment obligations that a gateway test suite cannot verify. What
changed with each version of the specification is in
[CHANGELOG.md](CHANGELOG.md).

```bash
mvn test -Dtest=ConformanceMatrixTest -Dsurefire.useFile=false
```

Full matrix and the error vocabulary: [docs/conformance.md](docs/conformance.md).

## Quick start

```bash
docker compose up --build
```

Six services: the gateway, its Postgres, and two member CDR nodes — EHRbase and
FerroEHR — each with its own database. Two demo patients have records on *both*
nodes, so a single query returns merged rows from two different CDR products.

```bash
BASE=http://localhost:8080

# Self-description, no credentials needed (N30).
curl -s -X OPTIONS $BASE/v1/ | jq

# One query, two CDR products, merged.
curl -s -X POST $BASE/v1/query/aql \
  -H 'Content-Type: application/json' \
  -d '{"q":"SELECT c/uid/value FROM EHR e CONTAINS COMPOSITION c"}' \
  | jq '.rows, .meta.federation.endpoints'
```

> The demo stack ships a published encryption key and member CDRs with their own
> authentication disabled. Do not use it as the base of a deployment.

More: [docs/running.md](docs/running.md).

## Configuration

Everything is under `federation.*`. The essentials:

| Property | Default | Meaning |
|---|---|---|
| `federation.registry.bootstrap-file` | — | Registry document applied at startup |
| `federation.security.registry-secret-key` | — | Encrypts stored outbound credentials |
| `federation.timeouts.overall-budget` | `15s` | Ceiling for the whole fan-out (N38) |
| `federation.localization.mode` | `none` | Ask-all fallback, or a regional adapter |

Full reference: [docs/configuration.md](docs/configuration.md).

## Architecture

One Spring Boot application over one Postgres. It holds no clinical data: every
record it returns was fetched from a member node during the request that
returned it.

ArchUnit tests enforce the package boundaries and **Invariant 0**: a federated
query does no synchronous database work. Nothing on that path records anything,
as audit is out of scope in the specification (§2.2).

[docs/architecture.md](docs/architecture.md).

## Extending: regional adapters

Concrete national services — record locators, consent authorities — live in the
specification's *informative* Annex B, and §2.4 provides for a region supplying
a different Annex B without touching §1–§18.

This repository has the `PatientLocalizationService` SPI and two stubs that
document how to implement an adapter. Start from one of the stubs.

[docs/adapters.md](docs/adapters.md).

## Contributing

Contributions are welcome. Cite the specification by §, N-number or CP-number.
**A change to federation behaviour must move the conformance matrix.**

See [CONTRIBUTING.md](CONTRIBUTING.md).

**Security issues and anything involving real patient data go through
[private disclosure](https://github.com/syntaric/openehr-federation-ref/security/advisories/new),
never a public issue.** This gateway sits in front of clinical record
repositories: do not attach logs, AQL or response bodies from a live system to
anything public.

## License

[Apache-2.0](LICENSE). The specification itself is published separately under
CC0.
