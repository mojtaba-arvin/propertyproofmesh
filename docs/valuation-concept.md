# PropertyProofMesh — Conceptual Valuation and Evidence Model

**Conceptual only. This document defines product language and user-facing evidence relationships; it does not specify an algorithm, data schema, architecture, or implementation. Product implementation remains DEFERRED.**

## Purpose

The concept is to make an indicative property-value range understandable and reviewable. The user should be able to see what evidence is being considered, what assumptions connect that evidence to the subject property, and where uncertainty or missing information limits the conclusion.

## Main concepts

### Subject property

The property a user wants to understand. Its description may include geography, property type, area, age, floor, condition, amenities, legal/physical attributes, and other locally relevant characteristics. The necessary attribute set is not yet validated and must not be assumed complete.

### Evidence observation

A dated observation about a property or market. Its meaning must be explicit:

- Listing/asking-price observation.
- Negotiated-price observation.
- Completed-transaction observation.
- Professional appraisal or valuation opinion.
- General market indicator.

These observation types are not interchangeable. Each requires source identity, timestamp, geography, units/currency, coverage, rights, and quality status before use.

### Comparable property

A property considered relevant to the subject for a stated purpose. A comparable is not “similar” merely because it shares a neighborhood or headline area. Differences, missing attributes, observation dates, and the reason it is considered relevant must be visible to a reviewer.

### Local-market context

A summary of market conditions within a clearly defined geography and period. It must state what is measured and from which permitted sources. It must not be described as a completed-transaction index if it is based on asking prices.

### Assumption

A statement needed to interpret or compare evidence, such as an attribute value, property condition, date adjustment, or geographic boundary. Assumptions must be visible and distinguishable from observed facts.

### Indicative value range

A possible future decision-support output. It should be a range with a clear observation date, currency/unit, geography, property segment, evidence summary, and limitations. It is not a certified appraisal, guaranteed sale price, or lending/collateral value.

### Uncertainty and abstention

Uncertainty describes limitations in evidence and inference. It may arise from sparse comparables, stale observations, conflicting sources, missing attributes, unusual properties, or market changes. If evidence falls outside a reviewed and validated scope, the concept should abstain rather than display an unsupported number.

### Human review

A qualified professional may review a result where the context is consequential, the evidence is conflicting, or the case falls outside a validated segment. The existence, qualifications, independence, and accountability of any reviewer remain unestablished.

## Conceptual relationship

The intended explanation connects:

1. A subject property and the attributes known about it.
2. The comparable properties considered and the differences between them.
3. The source observations and their type, dates, rights, and quality.
4. The local-market context and its geographic/time limits.
5. The assumptions used to interpret the observations.
6. The uncertainty and known evidence gaps.
7. A potential indicative range—or an explicit abstention.
8. Any required qualified human review.

This is a user-facing conceptual relationship, not an execution sequence or technical architecture.

## Evidence quality questions

For each observation, a future reviewed methodology must answer:

- Is the source authoritative for the stated observation type?
- Is the data lawfully available for this specific use?
- Is the timestamp meaningful and sufficiently current?
- Is the property identity reliable without exposing unnecessary personal information?
- Is the observation a listing, negotiation, completed sale, or appraisal?
- Are duplicate, manipulated, incomplete, or stale records identified?
- Are units, currency, area definitions, and property attributes comparable?
- Is the geography specific enough to support the comparison?
- Does the evidence represent the intended user segment and time period?

## User-facing explanation principles

- State the target being estimated and the observation date.
- Show a range rather than false precision.
- Identify the evidence types and the limitations of each.
- Distinguish observed facts from assumptions and inferred comparisons.
- Explain why the evidence may not apply to a different property or neighborhood.
- State when the evidence is insufficient and no estimate should be shown.
- Remind users that the output is indicative decision support, not certified appraisal or financial/legal advice.

## Boundaries

This concept does not verify title, ownership, encumbrances, construction quality, structural safety, legal compliance, or transaction completion unless a future separate and lawful evidence process establishes those facts. It does not authorize scraping, production data ingestion, model training, automated valuation, or regulated use.

The current readiness decision remains DEFERRED. See [Product Readiness and Evidence Gates](product-readiness-evidence.md).
