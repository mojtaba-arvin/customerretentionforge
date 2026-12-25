# Discovery and validation

## Purpose

This document records questions and proposed validation expectations that remain open for the CustomerRetentionForge product concept. It is not an approved execution plan, retention methodology, campaign policy, architecture, privacy assessment, or release gate.

## Users and retail context

- Who is the primary buyer and day-to-day user?
- Which retail sectors, categories, geographies, and customer relationships should be considered first?
- Which retention and repeat-purchase decisions are most valuable to the intended team?
- Which existing CRM, loyalty, commerce, analytics, and marketing workflows are relevant?
- What should the product own, and what should remain in existing systems?

## Purchase and interaction data

- Which purchase, order, return, service, and interaction sources are available under appropriate rights?
- What are the authoritative definitions for customer, household, order, purchase, and repeat purchase?
- How are refunds, cancellations, returns, and incomplete transactions represented?
- How are data freshness, missing periods, channel gaps, and conflicting records surfaced?
- What customer identity or household-linking rules are permitted?

## Churn-risk and retention signals

- What does churn mean for the selected retail segment and purchase cycle?
- Which observation window and prediction horizon, if any, are useful?
- How should seasonality, availability, pricing, promotions, channel changes, and customer lifecycle affect interpretation?
- Which signals warrant human review without being treated as verified customer intent?
- How are false positives, false negatives, and changing customer patterns evaluated?

## Repeat purchase and retention planning

- Which repeat-purchase opportunities are meaningful for the intended retail workflows?
- What retention actions are currently allowed by policy?
- How should customer preferences and communication permissions constrain suggested actions?
- Who approves contact, discount, loyalty treatment, or other commercial offers?
- Does the product stop at insight and prioritization, support action planning, or include campaign execution?

## Customer-value definition and measurement

- What customer-value measure is meaningful to the retailer?
- Which horizon, cohort, revenue, margin, cost, or frequency definitions are appropriate?
- How are acquisition and retention costs included?
- What comparison design is needed to evaluate a retention action?
- How are seasonality, promotions, pricing, availability, and other concurrent changes handled?
- What evidence is needed to distinguish correlation from incremental impact?

## Privacy, customer rights, and commercial governance

- Which lawful basis and data-use agreements apply to each source?
- What customer notice, consent, preference, and opt-out requirements apply?
- Which personal or sensitive data may appear in purchase and interaction histories?
- What access, tenant separation, minimization, retention, deletion, and audit controls are required?
- How can a customer or authorized employee challenge or correct an inferred churn/value signal?

## Proposed validation expectations

The product research suggested the following categories as possible checks. They are retained as proposed validation expectations, not approved requirements or evidence of existing implementation.

1. Every churn or retention signal should identify its source data, observation period, and relevant coverage limitations.
2. Purchase behavior should be interpreted in the context of category cycles, seasonality, pricing, availability, and customer lifecycle where those factors matter.
3. A churn-risk indicator should remain distinguishable from verified customer intent or a guaranteed prediction.
4. Retention suggestions should identify their assumptions and remain subject to retailer policy and human approval.
5. Customer-value measures should use explicit definitions, cohorts, horizons, and cost assumptions.
6. Retention impact should not be attributed causally without a suitable measurement design and evidence.
7. Customer purchase and interaction data should respect rights, preferences, purpose limitation, access, retention, deletion, and audit requirements.

## Evidence required before claims are made

Do not claim churn-prediction accuracy, retained revenue uplift, improved repeat-purchase rate, customer-lifetime-value improvement, incremental ROI, lower campaign costs, privacy compliance, or production readiness without evidence appropriate to the exact retail segment, purchase cycle, customer population, and evaluation method.

Useful evidence may eventually include authorized de-identified purchase histories, repeat-purchase and return events, relevant customer interactions, known churn outcomes under appropriate permissions, retention-action histories, customer-value definitions, and controlled or otherwise suitable evaluation comparisons. The exact evidence set, sample scope, and pass criteria have not been selected.

## Decisions intentionally left open

No architecture or implementation decision is established by this document. It does not choose CRM or loyalty integrations, customer identity graphs, churn algorithms, scoring thresholds, customer-lifetime-value formulas, offer optimization, pricing or discount rules, campaign or messaging vendors, activation orchestration, data schemas, databases, APIs, programming languages, model providers, deployment platforms, delivery forms, or release processes.

Those decisions should follow validated retail workflows, lawful customer-data use, human commercial authority, methodological review, and measurable evaluation evidence rather than being inferred from this discovery note.
