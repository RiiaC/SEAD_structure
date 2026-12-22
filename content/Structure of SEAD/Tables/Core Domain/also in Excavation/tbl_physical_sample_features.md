---
publish: true
permalink: /Structure of SEAD/Tables/Core Domain/also in Excavation/tbl_physical_sample_features.md
created: 2026-07-24T09:34:41.330Z
modified: 2026-12-22T14:29:07.244Z
published: 2026-12-22T14:29:07.244Z
table_name: tbl_physical_sample_features
primary_key: "[[physical_sample_feature_id]]"
columns:
  - "[[date_updated]]"
foreign_keys:
  - "[[feature_id]]"
  - "[[physical_sample_id]]"
connected_tables:
  - "[[tbl_features]]"
  - "[[tbl_physical_samples]]"
required: No
role: bridge
domain:
  - core
  - excavation
---

> [!abstract] Many-to-many bridge connecting physical samples to archaeological features.
> This allows a feature to be related to multiple samples and a sample to be linked to multiple features. This supports scenarios where samples originate from nested feature groups or features with multiple identifiers.
