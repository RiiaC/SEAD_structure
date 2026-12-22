---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity location.md
created: 2026-07-24T09:34:07.968Z
modified: 2026-12-22T14:10:38.599Z
published: 2026-12-22T14:10:38.599Z
Entity_Name: location
Type: Excel File(OpenPyXL)
Public_ID: "[[location_id]]"
Target_Entity: "[[Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity location_type]]"
Local_Keys:
  - "[[location_type_id]]"
Remote_Keys: "[[location_type_id]]"
SEAD_table: "[[tbl_locations]]"
status:
---

> [!note] Since I had already compiled the location information into the locations sheet of the radiocarbon\_Glykou\_etal\_2021\_input.xlsx this entity accesses that sheet and imports the columns. In addition the entity is linked to the location\_type entity through their common locaiton\_type\_id columns.

![[images/Entity location schema.png]]
