---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/Entity data_type.md
created: 2026-12-17T14:13:01.564Z
modified: 2026-12-17T14:27:25.097Z
published: 2026-12-17T14:27:25.097Z
Entity_Name: data_type
Type:
Source_entity:
Public_ID:
columns:
Target_Entity:
Local_Keys: []
Remote_Keys:
SEAD_table: "[[tbl_data_types]]"
status:
---

> [!info] Radiocarbon data falls under [[data_type_id]] = 14, Uncalibrated dates

> [!abstract] Target model requirements
> **Role:** classifier
> **Description:** Controlled vocabulary for the type of data produced by an analytical method.
> **Target table:** `tbl_data_types`
> Required columns
>
> - `data_type_name`
>
> Required links
>
> - Target: data\_type\_group (not in project)
>   Conditional (Required only if final reconciliation selects one or more rows from `data_type` for insertion.)

# YAML as of 2026-12-17

````
.
```
````
