---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/Entity analysis_value.md
created: 2026-12-17T12:04:52.515Z
modified: 2026-12-17T12:08:17.729Z
published: 2026-12-17T12:08:17.729Z
Entity_Name: analysis_value
Type: Data (Derived)
Source_entity: "[[Example dataset mapping/AFL Radiocarbon Data mapping/Entity datasheet|Entity datasheet]]"
Public_ID: "[[analysis_value_id]]"
columns:
  - "[[analysis_entity_id]]"
  - "[[analysis_value]]"
  - "[[value_class_id]]"
Target_Entity:
Local_Keys: []
Remote_Keys:
SEAD_table:
status:
---

> [!info]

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
