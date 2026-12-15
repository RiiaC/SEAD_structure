---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/Entity activity_type.md
created: 2026-12-15T07:18:20.185Z
modified: 2026-12-15T07:50:36.398Z
published: 2026-12-15T07:50:36.398Z
Entity_Name: " activity_type"
Type: Data (Derived)
Source_entity: "[[Example dataset mapping/Strucke Data-mapping/Entities/Entity datasheet|Entity datasheet]]"
Public_ID: activity_type_id
columns:
  - "[[activity_type]]"
  - "[[description]]"
Target_Entity: Entity taxa_seasonality
Local_Keys: []
Remote_Keys:
SEAD_table: "[[tbl_activity_types]]"
status:
---

> [!info] This is where we will put the [[C. Biological Age]] data
> as of Dec 2026, Victoria and I agreed that this is a much better table for the biological age notations than trying to put them in the "abundance modifications" table. However, it requires a link to [[tbl_taxa_seasonality]] through which it can link to taxa

# suggestion for putting AFL biological age data into [[tbl_activity_types]]

| [[activity_type_id]] | [[activity_type]] | [[description]] |
| -------------------- | ----------------- | --------------- |
| (needs creating)     | bological age     | nd              |
| (needs creating)     | bological age     | 0-3 m           |
| (needs creating)     | bological age     | 3-10 m          |
| (needs creating)     | bological age     | subadult        |
| (needs creating)     | bological age     | adult           |
| (needs creating)     | bological age     | juvenile        |

# YAML as of 2026-12-15

````
.
```
````
