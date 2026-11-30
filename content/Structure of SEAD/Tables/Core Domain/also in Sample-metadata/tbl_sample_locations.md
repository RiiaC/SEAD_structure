---
publish: true
permalink: /Structure of SEAD/Tables/Core Domain/also in Sample-metadata/tbl_sample_locations.md
created: 2026-07-24T09:34:41.370Z
modified: 2026-11-30T13:50:48.156Z
published: 2026-11-30T13:50:48.156Z
table_name: tbl_sample_locations
primary_key: "[[sample_location_id]]"
columns:
  - "[[date_updated]]"
  - "[[location]]"
foreign_keys:
  - "[[physical_sample_id]]"
  - "[[sample_location_type_id]]"
connected_tables:
  - "[[tbl_physical_samples]]"
  - "[[tbl_sample_location_types]]"
---

Contains information about the locations of samples based on predefined types.
