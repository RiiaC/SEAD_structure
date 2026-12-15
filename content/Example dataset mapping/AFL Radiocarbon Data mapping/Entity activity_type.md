---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/Entity activity_type.md
created: 2026-12-15T07:18:20.185Z
modified: 2026-12-15T08:46:28.200Z
published: 2026-12-15T08:46:28.200Z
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

| [[activity_type_id]] | [[activity_type]] | [[description]]                                                          |     |
| -------------------- | ----------------- | ------------------------------------------------------------------------ | --- |
| (needs creating)     | nd                | the biological age (at time of death) was not determined for this animal |     |
| (needs creating)     | 0-3 m             | the bioloical age (at time of death) for the animal was 0-3 months       |     |
| (needs creating)     | 3-10 m            | the bioloical age (at time of death) for the animal was 3-10 months      |     |
| (needs creating)     | subadult          | the bioloical age (at time of death) for the animal was "sub adult"      |     |
| (needs creating)     | adult             | the bioloical age (at time of death) for the animal was "adult"          |     |
| (needs creating)     | juvenile          | the bioloical age (at time of death) for the animal was "juvenile"       |     |

![[Pasted image 20261215094235.png|500]]

> [!abstract] Target model requirements
> Role: classifier
> Description: Controlled vocabulary describing biological activities recorded for taxa.
> Target table: tbl\_activity\_types
> Required columns: No required columns.
> Required links: No required links.

# YAML as of 2026-12-15

````
.
```
````
