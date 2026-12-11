---
publish: true
permalink: /Structure of SEAD/Tables/Core Domain/also in Spatial/tbl_locations.md
created: 2026-07-24T09:34:41.048Z
modified: 2026-12-10T13:50:10.604Z
published: 2026-12-10T13:50:10.604Z
table_name: tbl_locations
primary_key: "[[location_id]]"
columns:
  - "[[date_updated]]"
  - "[[default_lat_dd]]"
  - "[[default_long_dd]]"
  - "[[location_name]]"
foreign_keys:
  - "[[location_type_id]]"
connected_tables:
  - "[[tbl_location_types]]"
required: Yes
role: lookup
domain:
  - core
  - spatial
---

> [!abstract] Geographic location referenced by sites and other context entities.
> Represents geographical locations, typically defined by regions. These can be current or historical locations.
