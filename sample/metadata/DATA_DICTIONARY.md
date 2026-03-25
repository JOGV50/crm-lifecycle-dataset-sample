# DATA_DICTIONARY.md

This dictionary explains the role of each table in the public 75-deal CRM lifecycle sample and gives lightweight guidance on how to interpret the most important fields.

This package intentionally preserves source column names from the scrubbed build so the public sample stays structurally consistent with the larger dataset.

---

## Table overview

### `tables/deals_sample_75.csv`
Primary deal-level table.

**Grain:** one row per deal  
**Primary key:** `deal_id_hash`

Typical field groups in this table may include:
- hashed identifiers
- pipeline and stage fields
- deal timing or close context
- lifecycle segmentation fields
- bucketed commercial / operational attributes
- redaction-safe normalized fields

**Important fields to look for:**
- `deal_id_hash`  
  Hashed identifier for the deal. Use this to join to the bridge table.

- `pipeline_code`  
  Normalized pipeline identifier. Useful for segmenting deals into major workflow lanes.

- `stage_code`  
  Normalized stage identifier. Useful for current-state or stage-level segmentation.

- `stage_code_at_close`  
  Close-state stage marker when present. Helpful for close-outcome style analysis.

Other fields in this file should be interpreted as deal-level attributes preserved because they remained useful after scrubbing.

---

### `tables/tickets_sample_linked.csv`
Primary ticket-level table.

**Grain:** one row per ticket  
**Primary key:** `ticket_id_hash`

Typical field groups in this table may include:
- hashed identifiers
- ticket status or stage fields
- timing fields
- service / support-side descriptors
- other normalized ticket attributes retained after redaction

**Important fields to look for:**
- `ticket_id_hash`  
  Hashed identifier for the ticket. Use this to join from the bridge table.

Because this table is limited to linked tickets, every ticket here is part of the relationship layer shown in this public sample.

---

### `tables/bridges/deal_ticket_bridge_v1.csv`
Bridge table connecting deals and tickets.

**Grain:** one row per deal-to-ticket relationship  
**Columns:**
- `deal_id_hash`
- `ticket_id_hash`

Use this file to join the commercial and service/support tables together.

**Relationship path:**
- `deals_sample_75.csv`.`deal_id_hash`
- `deal_ticket_bridge_v1.csv`.`deal_id_hash`
- `deal_ticket_bridge_v1.csv`.`ticket_id_hash`
- `tickets_sample_linked.csv`.`ticket_id_hash`

---

## Join guidance

### Join deals to bridge
Join `deals_sample_75.csv` to `deal_ticket_bridge_v1.csv` using `deal_id_hash`.

### Join bridge to tickets
Join `deal_ticket_bridge_v1.csv` to `tickets_sample_linked.csv` using `ticket_id_hash`.

---

## Notes on column naming

This public sample preserves source-style column names so it remains aligned with the broader scrubbed dataset.

That means:
- some fields may look operational rather than marketing-friendly
- naming favors consistency with the source build
- the public sample is intended for technical evaluation first

---

## Notes on redaction

The package preserves structure while removing direct identifying content.

General rules applied to the public sample:
- identifiers are hashed
- direct personal/customer identifiers are removed
- the sample is intended for structure, relationships, and analytics testing rather than identity-level review

---

## Use this file alongside

- `metadata/README.md` for package overview and intended use
- `metadata/REDACTION_SCOPE.md` for redaction summary
- `qa/ROW_COUNTS.tsv` for row-count checks
- `qa/FOREIGN_KEY_INTEGRITY.json` for relationship validation
