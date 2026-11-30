---
publish: true
permalink: /Structure of SEAD/Tables/Ungrouped/tbl_analysis_entity_ages.md
created: 2026-07-24T09:34:40.843Z
modified: 2026-11-30T13:55:34.357Z
published: 2026-11-30T13:55:34.357Z
table_name: tbl_analysis_entity_ages
primary_key: "[[analysis_entity_age_id]]"
columns:
  - "[[age_older]]"
  - "[[age_range]]"
  - "[[age_younger]]"
  - "[[age]]"
  - "[[date_updated]]"
  - "[[dating_specifier]]"
foreign_keys:
  - "[[analysis_entity_id]]"
  - "[[chronology_id]]"
connected_tables:
  - "[[tbl_analysis_entities]]"
  - "[[tbl_chronologies]]"
---

> [!info] Represents a virtual entity that defines a single proxy within a specific physical sample, acting as a statistical sample. A physical sample can contain multiple analysis entities, each linking various proxies. This structure facilitates the precise recording of specific species used in methods like radiocarbon dating.
