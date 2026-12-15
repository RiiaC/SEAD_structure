---
publish: true
permalink: /Structure of SEAD/Tables/Taxonomy Domain/tbl_taxa_seasonality.md
created: 2026-07-24T09:34:41.451Z
modified: 2026-12-15T07:30:30.835Z
published: 2026-12-15T07:30:30.835Z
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
