---
publish: true
permalink: /Structure of SEAD/Tables/Ungrouped/tbl_sample_group_description_type_sampling_contexts.md
created: 2026-07-24T09:34:41.239Z
modified: 2026-11-30T13:48:55.505Z
published: 2026-11-30T13:48:55.505Z
table_name: tbl_sample_group_description_type_sampling_contexts
primary_key: "[[sample_group_description_type_sampling_context_id]]"
columns:
  - "[[date_updated]]"
foreign_keys:
  - "[[sample_group_description_type_id]]"
  - "[[sampling_context_id]]"
connected_tables:
  - "[[tbl_sample_group_description_types]]"
  - "[[tbl_sample_group_sampling_contexts]]"
---

Associates description types with sampling methods. Specifically used for dendrochronology to group description types based on detail levels, indicating how fields relate to dendrochronological analysis of buildings.
