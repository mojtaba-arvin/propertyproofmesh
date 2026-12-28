# PropertyProofMesh Capability Scope

**Status: candidate scope only. All product capabilities below are proposed, not implemented or verified. Product implementation remains DEFERRED.**

## Candidate capability areas

| Capability area | Intended user outcome | Evidence required before implementation |
|---|---|---|
| Property context | Describe the subject property consistently | Agreed property taxonomy, attribute definitions, units, validation rules, and user workflow |
| Comparable evidence | Review similar properties and why they may be relevant | Lawful source rights, comparable criteria, source provenance, freshness, and minimum evidence thresholds |
| Market context | Understand local price context over a stated period | Permissioned representative coverage, geographic boundaries, temporal semantics, and source-quality controls |
| Indicative value range | See a range rather than an unexplained point estimate | Reviewed methodology, benchmark, calibration, uncertainty reporting, and explicit abstention criteria |
| Explanation and assumptions | Understand the evidence and limitations behind a result | User-tested explanation format, traceable evidence, and review of misleading interpretations |
| Human review | Escalate ambiguous or consequential cases | Qualified reviewer role, documented review procedure, and accountability |
| Evidence quality | Recognize stale, missing, duplicated, or conflicting observations | Defined quality policy and measurable evidence-quality tests |
| Market exploration | Compare areas or property categories | Permissioned coverage, minimum sample rules, and a validated user need |

## Proposed user journey

1. A user identifies a property and the decision they are trying to make.
2. The user supplies or reviews the property attributes needed for a meaningful comparison.
3. The product presents only evidence that is permitted for the stated purpose and sufficiently current.
4. Comparable evidence and local context are shown with their source type, date, and limitations.
5. If the evidence meets a reviewed threshold, an indicative range may be presented with assumptions and uncertainty.
6. If evidence is insufficient, contradictory, stale, or outside the validated scope, the product abstains rather than inventing a value.
7. The user can take the evidence to a qualified real-estate professional for independent review.

This is a conceptual journey, not a current workflow or product specification.

## Evidence distinctions that must remain visible

- **Asking price:** a seller/agent's advertised amount; it is not proof of a completed sale.
- **Negotiated price:** an agreed amount that may not be independently recorded or verified.
- **Completed transaction price:** an amount associated with a completed transaction, subject to source authority, timestamp, coverage, and lawful use.
- **Professional appraisal:** a separate professional opinion governed by its own qualifications, standards, and applicable rules.
- **Model estimate:** a future indicative output; it is not an observed transaction or certified appraisal.

These categories must not be silently mixed or described as equivalent.

## Explicit non-goals

PropertyProofMesh is not intended to provide:

- Certified, statutory, or professional appraisal.
- A guaranteed sale price, purchase price, rent, or investment return.
- Lending, mortgage, collateral, credit, insurance, or regulated financial decisions.
- Legal advice, title verification, ownership verification, encumbrance checks, or fraud certification.
- Building inspection, structural engineering, safety assessment, or defect detection.
- Brokerage, listing marketplace, lead resale, negotiation, or transaction execution.
- A market index or city-wide coverage claim without a defined, licensed, representative data basis.
- Automated scraping or model training on data without documented rights.

## Guardrails for any future concept validation

- Show the observation date, currency, unit, geography, property type, and evidence coverage.
- Keep source provenance and source class visible; do not imply a listing is a transaction.
- Make assumptions and known missing attributes explicit.
- Describe uncertainty in language users can understand; do not imply precision unsupported by evidence.
- Abstain when the sample is sparse, stale, conflicting, or outside a validated population.
- Require qualified human review for consequential use.
- Do not expose personal or property-linked data beyond the documented permitted purpose.
- Do not use the product as the sole basis for lending, collateral, legal, or regulated decisions.

## Deferred readiness dependencies

The [Product Readiness and Evidence Gates](product-readiness-evidence.md) remain authoritative for data rights, transaction semantics, valuation methodology, uncertainty, privacy/security, legal/professional boundaries, benchmark, and accountable ownership. This document does not mark any of those gates as passed.
