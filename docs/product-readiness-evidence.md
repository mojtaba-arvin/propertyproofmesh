# Product Readiness and Evidence Gates

**Decision: NOT READY — product implementation remains DEFERRED.**

This document records the evidence required before PropertyProofMesh can move beyond concept/readiness work. It does not establish that the evidence exists, that a source is licensed, or that a valuation method is valid. The repository currently describes a proposed explainable real-estate valuation concept focused on Iran; it does not provide verified valuation functionality, an approved production data source, a benchmark, or an accuracy result.

## Current evidence register

| Gate | Current status | Evidence required to change status |
|---|---|---|
| Product ownership and workflow | UNKNOWN | Named accountable product owner; validated user roles; initial geography and property types; observed buyer/agent workflow and documented decisions |
| Data rights and provenance | UNKNOWN | Identified source owner and source terms; lawful basis and permitted purpose; rights to collect, store, transform, display, attribute, redistribute, and retain each data class |
| Transaction semantics | UNKNOWN | Explicit distinction between asking, negotiated, and completed prices; documented source of truth and timestamp semantics |
| Data quality | UNKNOWN | Rules and measured handling for duplicates, stale or manipulated listings, missing attributes, inconsistent units, and unverifiable records |
| Valuation methodology | UNKNOWN | Reviewed methodology; comparable-selection policy; minimum sample/evidence thresholds; treatment of sparse markets and out-of-distribution properties |
| Uncertainty and validation | UNKNOWN | Calibration protocol; uncertainty reporting; temporal and geographic holdouts; subgroup/error analysis; reproducible evaluation |
| Privacy and security | UNKNOWN | Data-flow inventory; purpose limitation; minimization; access control; retention/deletion; auditability; incident handling; security review |
| Human and regulatory boundaries | UNKNOWN | Human-review workflow; prohibited-use controls; review of applicable Iranian law and professional/appraisal boundaries by qualified counsel/domain experts |
| Benchmark and pilot | UNKNOWN | Permissioned representative dataset; baseline; acceptance thresholds; reproducible protocol; named pilot participants and written approval |
| Commercial model | UNKNOWN | Validated buyer and distribution model, including B2B/API assumptions and willingness-to-pay evidence |

No row is marked VERIFIED or PARTIAL because the currently inspected repository materials and open readiness issue define requirements but do not supply the underlying evidence.

## Data-rights requirements

Before any data is acquired or used, create a source register for each proposed dataset. At minimum record:

- Source owner, source URL or contract reference, and date reviewed.
- Data categories and geographic/time coverage.
- Collection and access mechanism, including any API or scraping restrictions.
- Lawful basis, permitted purpose, and whether commercial use is allowed.
- Rights for storage, normalization, derived features, display, attribution, redistribution, and onward access.
- Retention period, deletion obligations, and any restrictions on combining sources.
- Evidence of approval by the rights holder and the accountable product owner.

Publicly visible listings are not automatically licensed for bulk collection, commercial reuse, redistribution, or model training. Do not collect or ingest real property, owner, agent, buyer, or transaction data until the relevant permissions and privacy review are documented.

## Privacy and security requirements

A future data-flow and threat review must identify personal and property-linked information, collection points, processors, storage locations, access roles, exports, logs, backups, and deletion paths. It must define data minimization, purpose limitation, access logging, least privilege, retention, deletion, incident response, and handling of requests from data subjects or rights holders.

Do not put personal data, private records, access credentials, or confidential source material in this public repository, GitHub Issues, fixtures, logs, or CI artifacts. Use synthetic data for engineering tests unless a separately approved and controlled test dataset exists.

## Valuation and evidence requirements

A valuation proposal must specify the target value being estimated, observation date, currency/unit, geography, property type, and intended decision context. It must distinguish asking prices from negotiated and completed transaction prices and describe how each source is weighted and qualified.

The methodology review must define comparable selection, feature availability, missing-data behavior, duplicate resolution, temporal leakage prevention, sparse-market behavior, out-of-distribution detection, and minimum evidence thresholds. It must not produce an estimate when those thresholds are not met.

Evaluation must use a permissioned, representative benchmark with temporal and geographic separation. Report calibration and error distributions, coverage, subgroup performance, uncertainty, failure modes, and comparison against a documented baseline. A single aggregate metric or a set of scraped asking prices is not sufficient to support appraisal-grade or lending-related claims.

## Human, safety, and regulatory boundaries

Any future result must be presented as decision support with visible evidence, assumptions, limitations, and uncertainty. It must not be described as a certified appraisal or used as the sole basis for lending, collateral, financial, legal, or regulated decisions. Qualified human review and a documented escalation path are required.

Applicable Iranian data-protection, consumer, property, financial, and professional/appraisal requirements have not been established by this repository. A qualified legal and domain review is a prerequisite; this document is not legal advice and does not claim that any specific legal obligation has been satisfied.

## Go/no-go rule

The project remains **NO-GO for implementation and production data integration** until all readiness gates have inspectable evidence and the accountable product owner records an explicit decision. Documentation of a proposed gate, a public repository description, a green CI run, or a successful template initialization does not satisfy the gate.

Permitted work while deferred is limited to repository maintenance, documentation of evidence requirements, policy/CI upkeep, and synthetic-data-only engineering hygiene. Do not add a valuation algorithm, production connector, ingestion pipeline, customer workflow, live estimate, or performance claim under this readiness issue.

## Traceability

- Readiness issue: [#4](https://github.com/mojtaba-arvin/propertyproofmesh/issues/4)
- Repository product boundary: [README](../README.md)
- Bootstrap-managed files and repository-owned product documentation are governed separately by [bootstrap-manifest.json](../bootstrap-manifest.json).
