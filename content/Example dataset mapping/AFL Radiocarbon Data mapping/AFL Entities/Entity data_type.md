---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity data_type.md
created: 2026-12-17T14:13:01.564Z
modified: 2026-12-18T15:19:03.866Z
published: 2026-12-18T15:19:03.866Z
Entity_Name: data_type
Type: Fixed Values
Public_ID: data_type_id
columns:
  - "[[data_type_name]]"
  - "[[definition]]"
SEAD_table: "[[tbl_data_types]]"
status: complete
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

# YAML as of 2026-12-18

````
name: data_type
type: fixed
system_id: system_id
keys: []
columns:
  - data_type_name
  - definition
public_id: data_type_id
values:
  - - 1
    - null
    - Uncalibrated dates
    - Sample ages in uncalibrated values consisting of mean and error (+/-). Requires calibration to compare with calendar years.
```
````
