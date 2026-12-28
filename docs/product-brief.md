# PropertyProofMesh — Product Brief

**Status: candidate concept. Product implementation remains DEFERRED.**

## Product idea

PropertyProofMesh is a proposed explainable real-estate valuation decision-support concept focused on Iran. Its intended output is a reviewable property-value range supported by comparable properties, relevant property attributes, local-market context, visible assumptions, and explicit uncertainty.

It is not a listing marketplace, a certified appraisal, a property inspection, or a substitute for a qualified real-estate professional. No valuation algorithm, production data source, benchmark, or accuracy result is implemented or verified in this repository.

## Problem hypothesis

Property decisions are often made with incomplete, inconsistent, or difficult-to-compare evidence. Asking prices, negotiated prices, and completed transaction prices can describe different things; listing attributes may be missing, stale, duplicated, or inaccurate. A user may therefore struggle to understand why two apparently similar properties have different asking prices, or how much confidence to place in a quoted value.

This is a problem hypothesis, not a validated customer finding. The repository contains no user interviews, measured demand, approved data source, or pilot results.

## Intended value

If validated, the product could help a buyer, seller, property owner, or real-estate professional:

- Understand a plausible value range rather than rely on one unexplained number.
- Review which comparable properties and attributes influenced the range.
- Distinguish observed listing evidence from completed-transaction evidence.
- See data freshness, coverage gaps, assumptions, and uncertainty.
- Recognize when evidence is too sparse or unreliable to support an estimate.
- Prepare better questions for a qualified local professional.

These are intended outcomes, not current product capabilities or proven benefits.

## Candidate initial audience

Potential users include buyers, sellers/property owners, real-estate agents, investors, listing platforms, asset managers, and financial institutions. None is a validated customer or approved deployment commitment.

The first user, buyer, city/neighborhood, property type, and decision workflow remain OPEN. The project should not attempt to serve all of these audiences in an initial release.

## Candidate product boundary

The concept is decision support for property-market understanding. A result should be an explainable range with evidence and limitations, not a certified appraisal or an instruction to transact.

The concept must not be used as the sole basis for lending, collateral, financial, legal, tax, insurance, or other regulated decisions. Any consequential use requires qualified human review and a separate assessment of applicable professional and regulatory requirements.

## Current evidence state

- Product implementation: DEFERRED.
- Product owner and initial buyer/user workflow: UNKNOWN.
- Initial city, neighborhood, and property types: UNKNOWN.
- Licensed and permissioned source coverage: UNKNOWN.
- Valuation methodology and comparable-selection policy: UNKNOWN.
- Uncertainty calibration and benchmark performance: UNKNOWN.
- Privacy, retention, access, and security controls: UNKNOWN.
- Human-review and applicable Iranian legal/professional boundaries: UNKNOWN.
- Commercial model and willingness to pay: UNKNOWN.

The authoritative readiness record is [Product Readiness and Evidence Gates](product-readiness-evidence.md), and the current evidence audit is tracked in [Issue #4](https://github.com/mojtaba-arvin/propertyproofmesh/issues/4).

## Success hypotheses to validate

1. A specific user group has a recurring property decision that is not adequately served by existing listing and valuation products.
2. That group values transparent evidence and uncertainty more than a single headline price.
3. The required data can be lawfully accessed and used for the stated purpose.
4. The proposed evidence is sufficiently representative for a narrowly defined geography and property type.
5. Users understand the difference between an indicative estimate and a professional appraisal.
6. A buyer and distribution model exists without relying on unsupported claims of accuracy or data coverage.

## Non-goals

- Certified or statutory appraisal.
- Lending, collateral, credit, insurance, or regulated financial decision-making.
- Legal/title/ownership verification or property due diligence.
- Property inspection, structural assessment, or defect detection.
- Transaction brokerage, listing publication, or negotiation.
- Guaranteeing sale price, time-to-sale, investment return, or market direction.
- Collecting or scraping data without documented rights and permitted purpose.

## Go/no-go

No valuation implementation, production data integration, customer-facing estimate, deployment, or accuracy claim is authorized while the readiness decision remains DEFERRED. Documentation and evidence planning may continue using public product information and synthetic examples only.
