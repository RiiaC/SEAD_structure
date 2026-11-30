---
publish: true
permalink: /Structure of SEAD/Tables/Sample-metadata Domain/tbl_sample_group_descriptions.md
created: 2026-07-24T09:34:41.225Z
modified: 2026-11-30T14:17:29.370Z
published: 2026-11-30T14:17:29.370Z
table_name: tbl_sample_group_descriptions
primary_key: "[[sample_group_description_id]]"
columns:
  - "[[date_updated]]"
  - "[[group_description]]"
foreign_keys:
  - "[[sample_group_description_type_id]]"
  - "[[sample_group_id]]"
connected_tables:
  - "[[tbl_sample_group_description_types]]"
  - "[[tbl_sample_groups]]"
---

Contains definitions or descriptions of groups of samples, categorized by a specific description type.
