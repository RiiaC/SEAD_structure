---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/Entity site_location.md
created: 2026-07-24T09:34:08.025Z
modified: 2026-12-15T16:23:40.544Z
published: 2026-12-15T16:23:40.544Z
Entity_Name: site_location
Type: Data (Derived)
Public_ID: "[[site_location_id]]"
Target_Entity: "[[Example dataset mapping/AFL Radiocarbon Data mapping/Entity site|Entity site]]"
Local_Keys:
  - "[[site_id]]"
Remote_Keys: system_id
Target_Entity_2: "[[Example dataset mapping/AFL Radiocarbon Data mapping/Entity location|Entity location]]"
Local_Keys_2: "[[location_id]]"
Remote_Keys_2: system_id
SEAD_table: "[[tbl_site_locations]]"
status: complete
---

> [!note] Since I had already compiled the site location information into the site locations sheet of the radiocarbon\_Glykou\_etal\_2021\_input.xlsx, this entity accesses that sheet and imports the columns. In addition the entity is linked to the site entity through their common site\_id columns.

![[images/Entity site schema.png]]
