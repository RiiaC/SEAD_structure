---
publish: true
permalink: /Structure of SEAD/Tables/Taxonomy Domain/tbl_taxa_seasonality.md
created: 2026-07-24T09:34:41.451Z
modified: 2026-12-16T14:24:05.006Z
published: 2026-12-16T14:24:05.006Z
table_name: tbl_taxa_seasonality
primary_key: "[[seasonality_id]]"
columns:
  - "[[date_updated]]"
foreign_keys:
  - "[[activity_type_id]]"
  - "[[location_id]]"
  - "[[season_id]]"
  - "[[taxon_id]]"
connected_tables:
  - "[[tbl_activity_types]]"
  - "[[tbl_locations]]"
  - "[[tbl_seasons]]"
  - "[[tbl_taxa_tree_master]]"
---

Contains information about the specific parts of the year (e.g., Winter, June) during which certain activities or developmental stages of taxa occur (e.g., adult stage from June to August).

> [!warning] This is a table that applies only to the taxa level. One can't record traits of specific individuals (samples) from a species with this table
