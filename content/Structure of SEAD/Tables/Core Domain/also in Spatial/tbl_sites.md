---
publish: true
permalink: /Structure of SEAD/Tables/Core Domain/also in Spatial/tbl_sites.md
created: 2026-07-24T09:34:41.278Z
modified: 2026-12-10T13:53:38.400Z
published: 2026-12-10T13:53:38.400Z
table_name: tbl_sites
primary_key: "[[site_id]]"
columns:
  - "[[altitude]]"
  - "[[latitude_dd]]"
  - "[[longitude_dd]]"
  - "[[national_site_identifier]]"
  - "[[site_description]]"
  - "[[site_location_accuracy]]"
  - "[[site_name]]"
  - "[[site_uuid]]"
foreign_keys:
  - "[[site_preservation_status_id]]"
connected_tables:
  - "[[tbl_site_preservation_status]]"
required: Yes
role: lookup
domain:
  - core
  - spatial
url: https://humlab-sead.github.io/sead-schema/tables/tbl_sites.html
---

> [!abstract] Archaeological site anchored to a location.
> Records detailed information about each excavation or sampling location i.e. a defined location where samples have been collected through excavation.
