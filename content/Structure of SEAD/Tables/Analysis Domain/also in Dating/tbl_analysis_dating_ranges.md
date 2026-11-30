---
publish: true
permalink: /Structure of SEAD/Tables/Analysis Domain/also in Dating/tbl_analysis_dating_ranges.md
created: 2026-07-24T09:34:40.866Z
modified: 2026-11-30T13:18:56.667Z
published: 2026-11-30T13:18:56.667Z
table_name: tbl_analysis_dating_ranges
primary_key: "[[analysis_dating_range_id]]"
columns:
  - "[[high_is_uncertain]]"
  - "[[high_value]]"
  - "[[is_variant]]"
  - "[[low_is_uncertain]]"
  - "[[low_value]]"
foreign_keys:
  - "[[age_type_id]]"
  - "[[analysis_value_id]]"
  - "[[dating_uncertainty_id]]"
  - "[[high_qualifier]]"
  - "[[low_qualifier]]"
  - "[[season_id]]"
connected_tables:
  - "[[tbl_age_types]]"
  - "[[tbl_analysis_values]]"
  - "[[tbl_dating_uncertainty]]"
  - "[[tbl_seasons]]"
  - "[[tbl_value_qualifier_symbols]]"
required: No
role: fact
domain:
  - analysis
  - dating
---

> [!abstract] Qualified dating range attached to an analysis value.
> Storage for analysis values that represents a dating range.
