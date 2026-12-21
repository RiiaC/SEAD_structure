---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity analysis_value.md
created: 2026-12-17T12:04:52.515Z
modified: 2026-12-18T15:14:38.991Z
published: 2026-12-18T15:14:38.991Z
Entity_Name: analysis_value
Type: Data (Derived)
Source_entity: "[[Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity datasheet|Entity datasheet]]"
Public_ID: "[[analysis_value_id]]"
columns:
  - "[[analysis_entity_id]]"
  - "[[analysis_value]]"
  - "[[value_class_id]]"
Target_Entity: "[[Example dataset mapping/Strucke Data-mapping/Entities/Entity analysis_entity|Entity analysis_entity]]"
Local_Keys:
  - lab_nr
Remote_Keys: lab_nr
SEAD_table: "[[tbl_analysis_values]]"
status: outstanding_question
---

> [!info] This is where both colum [[I. R(t)]] and [[J. ±]] should wind up
> However, So far, the only analysis value here is the R(t) value.
>
> - [ ] &#x20;figure out what to do with the assiociated error, and how to see to it that it gets the right value class and is assiociated with the corosponding R(t) value.

> [!abstract] Target model requirements
> **Role:** fact
> **Description:** Core analysis value record attached to an analysis entity.
> **Target table:** `tbl_analysis_values`
> Required columns
>
> - `analysis_entity_id`
> - `analysis_value`
> - `value_class_id`
>
>   Required links
> - Target: analysis\_entity
> - Target: value\_class

# YAML as of 2026-12-17

````
.
```
````
