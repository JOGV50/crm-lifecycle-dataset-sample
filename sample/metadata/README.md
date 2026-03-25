# CRM Lifecycle Sample — 75 Deal Public Pack (v1.0)

An anonymized CRM lifecycle sample built for fast evaluation.

This public pack shows how **deals**, **service/support tickets**, and a **bridge table** fit together in a real B2B workflow without exposing PII. It is designed to help analysts, data buyers, ML builders, and product teams understand the shape and usefulness of the dataset in minutes.

---

## What this sample includes

### `tables/deals_sample_75.csv`
One row per deal in the public sample.

This table is the primary business grain for the package and includes:
- hashed deal identifiers
- lifecycle segmentation fields
- pipeline / stage context
- selected commercial or operational attributes that remain useful after redaction

### `tables/tickets_sample_linked.csv`
One row per ticket linked to the selected deal universe.

This table shows the service / support side of the lifecycle and allows users to evaluate how ticket activity connects to deal records.

### `tables/bridges/deal_ticket_bridge_v1.csv`
A join table connecting deals to tickets through hashed identifiers.

Columns:
- `deal_id_hash`
- `ticket_id_hash`

This file makes the relationship layer explicit and allows immediate join testing in SQL, Python, notebooks, or BI tools.

---

## Why this sample is useful

This package is intentionally small, but it still demonstrates the core value of the broader dataset:

- **Relational structure**  
  You can evaluate a real join path between commercial and support-side records.

- **Lifecycle context**  
  Deals include pipeline and stage information useful for segmentation and downstream analysis.

- **Analytics readiness**  
  The sample is structured for quick proof-of-concept work in SQL, pandas, DuckDB, Polars, Spark, or warehouse ingestion tests.

- **PII-safe evaluation**  
  Identifiers are hashed and direct personal/customer identifiers are removed.

- **Fast review**  
  A technical reviewer should be able to understand the package in under 5 minutes.

---

## Package design

This 75-deal sample was constructed to preserve the strongest relationship signal:

- all deals that had linked tickets in the source sample were included first
- additional non-linked deals were added to broaden pipeline and lifecycle coverage

That means the sample is not just small — it is also intentionally shaped to show the best of the dataset quickly.

---

## Relationship model

The simplest relationship path is:

`deals_sample_75.csv` → `deal_ticket_bridge_v1.csv` → `tickets_sample_linked.csv`

### Suggested first join
Join:
1. `deals_sample_75.csv` to `deal_ticket_bridge_v1.csv` on `deal_id_hash`
2. `deal_ticket_bridge_v1.csv` to `tickets_sample_linked.csv` on `ticket_id_hash`

---

## Example SQL

```sql
SELECT
  d.deal_id_hash,
  d.pipeline_code,
  d.stage_code,
  t.ticket_id_hash
FROM deals_sample_75 AS d
JOIN deal_ticket_bridge_v1 AS b
  ON d.deal_id_hash = b.deal_id_hash
JOIN tickets_sample_linked AS t
  ON t.ticket_id_hash = b.ticket_id_hash;
```

---

## What this pack is for

This sample is a good fit for:

- schema review
- join testing
- proof-of-concept analytics
- feature engineering exploration
- ingestion testing
- buyer evaluation
- public portfolio / discovery review

---

## What this pack is not

This package is **not**:
- a full historical CRM export
- a full event-history pack
- a complete benchmark bundle
- a replacement for the broader enterprise dataset

It is a compact discovery sample meant to show the structure, usefulness, and commercial potential of the larger scrubbed dataset.

---

## Redaction and privacy

This sample follows the same general redaction approach as the larger scrubbed CRM dataset:

- direct identifiers removed
- record keys hashed
- no raw names, emails, phone numbers, or direct customer identifiers included in this public pack

See `metadata/REDACTION_SCOPE.md` for the summary redaction note included with this package.

---

## QA and integrity

The package includes lightweight QA files so reviewers can validate the sample quickly:

- `qa/ROW_COUNTS.tsv`
- `qa/FOREIGN_KEY_INTEGRITY.json`
- `qa/SELECTION_NOTE.json`

These confirm row counts, relationship integrity, and the sample selection approach used for this public slice.

---

## Commercial note

This public sample is a discovery slice of a larger enterprise-ready scrubbed CRM dataset with broader lifecycle coverage, documentation, and packaging options.

The larger dataset is designed for teams that want more volume, wider workflow coverage, deeper lifecycle analysis, or custom delivery formats built from the same scrubbed data foundation.
