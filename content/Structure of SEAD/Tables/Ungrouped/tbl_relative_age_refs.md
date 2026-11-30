---
publish: true
permalink: /Structure of SEAD/Tables/Ungrouped/tbl_relative_age_refs.md
created: 2026-07-24T09:34:41.617Z
modified: 2026-11-30T13:58:02.792Z
published: 2026-11-30T13:58:02.792Z
table_name: tbl_relative_age_refs
primary_key: "[[relative_age_ref_id]]"
columns:
  - "[[date_updated]]"
foreign_keys:
  - "[[biblio_id]]"
  - "[[relative_age_id]]"
connected_tables:
  - "[[tbl_biblio]]"
  - "[[tbl_relative_ages]]"
---

Stores bibliographic references that define the accepted authority for a dating period, rather than the dating of a specific sample.
