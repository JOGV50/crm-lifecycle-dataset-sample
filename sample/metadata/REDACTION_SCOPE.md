# REDACTION_SCOPE.md

This public sample is designed to preserve **structure, relationships, and analytical usefulness** while removing direct identifying content.

It is a discovery-oriented slice of a larger scrubbed CRM lifecycle dataset and is intended for safe public evaluation on platforms such as GitHub and Kaggle.

---

## Redaction goals

The public pack is built to support:

- schema review
- relationship testing
- proof-of-concept analytics
- data product evaluation
- technical due diligence

without exposing identity-level customer or user information.

---

## What is protected

The redaction approach is intended to prevent direct identification of people, companies, or specific accounts represented in the source system.

In general, this means the public sample does **not** include raw:

- personal names
- company names
- email addresses
- phone numbers
- street addresses
- free-text identifiers that directly reveal customer identity
- direct system IDs from the source CRM when those IDs could expose the source environment

---

## What is preserved

The sample retains fields that remain useful after scrubbing, especially where they support:

- business-process understanding
- relational joins
- lifecycle segmentation
- pipeline and stage analysis
- service/support linkage
- technical validation of the package

This allows the sample to feel like real operational data without exposing the underlying identities behind the records.

---

## Identifier handling

Where identifiers are needed for joins or table relationships, the public sample uses **hashed identifiers**.

Examples include:
- `deal_id_hash`
- `ticket_id_hash`

These identifiers are preserved specifically so the package can still be used for:

- join testing
- notebook exploration
- warehouse ingestion trials
- relational modeling
- prototype analytics

---

## Relationship preservation

A core goal of this public sample is to preserve the relationship layer between commercial and service-side records.

That means the package keeps:

- deal-level records
- linked ticket records
- a bridge table mapping deal-to-ticket relationships through hashed keys

This makes the sample useful for real technical evaluation while keeping the underlying source identities protected.

---

## Public-sample limitations

This pack is intentionally limited for public release.

It is **not** intended to expose:
- the full source export
- complete historical event trails
- identity-level account review
- unrestricted source-system reconstruction

It is a compact, PII-safe evaluation sample.

---

## Intended use

This public pack is appropriate for:

- discovery and awareness
- technical review
- buyer evaluation
- sample joins
- proof-of-concept analysis
- portfolio-style dataset demonstration

For broader lifecycle coverage, larger row counts, or deeper documentation, the larger protected dataset would be the next step.

---

## Summary

This redaction model aims to strike the right balance between:

- **privacy protection**
- **analytical usefulness**
- **commercial presentation**

The result is a sample that can be shared publicly while still demonstrating that the underlying dataset is structured, relational, and operationally real.
